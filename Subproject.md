```diff
From 8eb8141de4c2d13755a0a05971371f0e2f1c3140 Mon Sep 17 00:00:00 2001
From: "jack@6k" <jiyuanyi1992@gmail.com>
Date: Wed, 9 Sep 2020 23:48:47 +0800
Subject: [PATCH] subproject demo

---
 CMakeLists.txt             |  8 ++++
 extra/CMakeLists.txt       |  9 ++++
 extra/my.cpp               |  9 ++++
 extra/my.h                 | 17 +++++++
 extra/tests/CMakeLists.txt |  2 +
 extra/tests/test.cpp       | 92 ++++++++++++++++++++++++++++++++++++++
 6 files changed, 137 insertions(+)
 create mode 100644 CMakeLists.txt
 create mode 100644 extra/CMakeLists.txt
 create mode 100644 extra/my.cpp
 create mode 100644 extra/my.h
 create mode 100644 extra/tests/CMakeLists.txt
 create mode 100644 extra/tests/test.cpp

diff --git a/CMakeLists.txt b/CMakeLists.txt
new file mode 100644
index 0000000..9f84337
--- /dev/null
+++ b/CMakeLists.txt
@@ -0,0 +1,8 @@
+cmake_minimum_required(VERSION 3.10 FATAL_ERROR)
+
+project(demo VERSION 0.0.1)
+
+SET(FAISS_ENABLE_GPU OFF CACHE BOOL "Disable support for GPU indexes.")
+SET(FAISS_ENABLE_PYTHON OFF CACHE BOOL "Do not build Python extension.")
+add_subdirectory(faiss)
+add_subdirectory(extra)
\ No newline at end of file
diff --git a/extra/CMakeLists.txt b/extra/CMakeLists.txt
new file mode 100644
index 0000000..d924394
--- /dev/null
+++ b/extra/CMakeLists.txt
@@ -0,0 +1,9 @@
+add_library(extra my.cpp)
+
+add_subdirectory(tests)
+
+# Handle `#include <extra/foo.h>`.
+target_include_directories(extra PUBLIC
+        $<BUILD_INTERFACE:${PROJECT_SOURCE_DIR}>
+        ../faiss
+        )
\ No newline at end of file
diff --git a/extra/my.cpp b/extra/my.cpp
new file mode 100644
index 0000000..a488d98
--- /dev/null
+++ b/extra/my.cpp
@@ -0,0 +1,9 @@
+//
+// Created by jack on 2020/9/9.
+//
+
+#include "my.h"
+
+int my::getA() const {
+    return a;
+}
diff --git a/extra/my.h b/extra/my.h
new file mode 100644
index 0000000..afb29a5
--- /dev/null
+++ b/extra/my.h
@@ -0,0 +1,17 @@
+//
+// Created by jack on 2020/9/9.
+//
+
+#ifndef DEMO_MY_H
+#define DEMO_MY_H
+
+#include <faiss/IndexIVFFlat.h>
+
+class my: public faiss::IndexIVFFlat {
+    int a;
+public:
+    int getA() const;
+};
+
+
+#endif //DEMO_MY_H
diff --git a/extra/tests/CMakeLists.txt b/extra/tests/CMakeLists.txt
new file mode 100644
index 0000000..7dea660
--- /dev/null
+++ b/extra/tests/CMakeLists.txt
@@ -0,0 +1,2 @@
+add_executable(test test.cpp)
+target_link_libraries(test PRIVATE faiss extra)
\ No newline at end of file
diff --git a/extra/tests/test.cpp b/extra/tests/test.cpp
new file mode 100644
index 0000000..02ae697
--- /dev/null
+++ b/extra/tests/test.cpp
@@ -0,0 +1,92 @@
+/**
+ * Copyright (c) Facebook, Inc. and its affiliates.
+ *
+ * This source code is licensed under the MIT license found in the
+ * LICENSE file in the root directory of this source tree.
+ */
+
+#include <cstdio>
+#include <cstdlib>
+#include <cassert>
+#include <random>
+
+#include <faiss/IndexFlat.h>
+#include <faiss/IndexIVFFlat.h>
+
+#include <extra/my.h>
+#include <iostream>
+
+using idx_t = faiss::Index::idx_t;
+
+int main() {
+    int d = 64;                            // dimension
+    int nb = 100000;                       // database size
+    int nq = 10000;                        // nb of queries
+
+    std::mt19937 rng;
+    std::uniform_real_distribution<> distrib;
+
+    float *xb = new float[d * nb];
+    float *xq = new float[d * nq];
+
+    for(int i = 0; i < nb; i++) {
+        for(int j = 0; j < d; j++)
+            xb[d * i + j] = distrib(rng);
+        xb[d * i] += i / 1000.;
+    }
+
+    for(int i = 0; i < nq; i++) {
+        for(int j = 0; j < d; j++)
+            xq[d * i + j] = distrib(rng);
+        xq[d * i] += i / 1000.;
+    }
+
+
+    int nlist = 100;
+    int k = 4;
+
+    faiss::IndexFlatL2 quantizer(d);       // the other index
+    faiss::IndexIVFFlat index(&quantizer, d, nlist);
+    assert(!index.is_trained);
+    index.train(nb, xb);
+    assert(index.is_trained);
+    index.add(nb, xb);
+
+    {       // search xq
+        idx_t *I = new idx_t[k * nq];
+        float *D = new float[k * nq];
+
+        index.search(nq, xq, k, D, I);
+
+        printf("I=\n");
+        for(int i = nq - 5; i < nq; i++) {
+            for(int j = 0; j < k; j++)
+                printf("%5zd ", I[i * k + j]);
+            printf("\n");
+        }
+
+        index.nprobe = 10;
+        index.search(nq, xq, k, D, I);
+
+        printf("I=\n");
+        for(int i = nq - 5; i < nq; i++) {
+            for(int j = 0; j < k; j++)
+                printf("%5zd ", I[i * k + j]);
+            printf("\n");
+        }
+
+        delete [] I;
+        delete [] D;
+    }
+
+
+
+    delete [] xb;
+    delete [] xq;
+
+    // extra
+    auto m = my();
+    std::cout << "extra: " << m.getA() << std::endl << m.ntotal << std::endl;
+
+    return 0;
+}
-- 
2.17.1
```