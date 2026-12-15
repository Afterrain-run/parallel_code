# Parallel Code Learning Repository

中山大学超算队招新练习。

包含以下 MPI 和 Pthreads 基础代码：
- `mpi_hello.c`：MPI 点对点通信 Hello World。
- `trap.c`：MPI 梯形积分法并行计算。
- `odd_even_sort.c`：MPI 并行奇偶交换排序。
- `bcast.c`：`MPI_Bcast` 集合通信，rank 0 把数据广播给所有进程。
- `vector_mult.c`：`MPI_Scatter` 分发两个向量，各进程做逐元素乘法后 `MPI_Gather` 收集结果。
- `pth_hello.c`：Pthreads 共享内存与互斥锁实战。

## 进阶项目

👉 **[gemm-opt](https://github.com/Afterrain-run/gemm-opt)**：在这些基础之上，从三重循环出发，依次用 Cache 分块、6×8 AVX2/FMA 寄存器微内核、OpenMP、2D SUMMA + `MPI_Ibcast` 双缓冲通信重叠把双精度矩阵乘法提速约 110 倍（达 OpenBLAS 的 87%），并用实测多级带宽构建 Hierarchical Roofline 模型定量定位每一步的硬件瓶颈。