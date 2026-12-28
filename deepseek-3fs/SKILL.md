# DeepSeek 3FS 分布式文件系统

一句话：DeepSeek 开源的 Fire-Flyer File System（3FS）——为 AI 训练与推理负载设计的高性能分布式文件系统，用现代 SSD 与 RDMA 网络提供共享存储层；当前默认分支 `vnext` 增加了纠删码（EC）支持与专用 KVCache 客户端。

官方仓库：https://github.com/deepseek-ai/3FS
许可：MIT（README License 段与 GitHub 页面标注一致，2026-12-28 核查）。注意默认分支是 `vnext`（非 `main`），与 main 的差异见 README 顶部 Note。

## 什么时候用

- 大规模 AI 训练/推理集群需要共享高吞吐存储：数据准备（分析管线输出的层次目录与大量中间结果）、dataloader（跨计算节点随机访问训练样本，免预取/洗牌）、大模型并行 checkpoint、推理 KVCache（比 DRAM 缓存容量大、成本低）。
- 想要强一致 + 熟悉文件接口，而不是学新存储 API：元数据服务无状态、由事务性 KV 存储（如 FoundationDB）支撑。
- 应用需要绕过 FUSE 直连：提供 FUSE、USRBIO（用户态 ring-based I/O）、原生文件系统与 blob 客户端多种接口。
- 不适合：单机/小规模存储（这是为数百存储节点、RDMA 网络设计的集群系统，构建与部署门槛高）；无 SSD/RDMA 基础设施时其性能前提不成立。

## 里面有什么/核心功能

- **解耦架构**：聚合数千块 SSD 吞吐与数百存储节点网络带宽，应用以位置无关方式访问存储。
- **强一致**：Chain Replication with Apportioned Queries（CRAQ）。
- **接口**：FUSE、USRBIO、原生 filesystem client、blob client；`vnext` 的 KVCache 客户端经 chunk API 直连存储服务（旧版把 KVCache 存为普通文件）。
- **文档**（README Documentation 段链接）：3FS Paper (PDF)、Native Filesystem Client、Python USRBIO and FUSE I/O Bindings、KVCache Client SDK、Blob KV Client、Chunk Engine、WebUI、Trash CLI 与 hf3fs_cli Utilities、Data Placement、Running 3FS Containers；组件文档在 `src/` 下。
- **官方性能数据**（README Performance 段，项目方生产集群口径，当参考不当保证）：240 节点生产集群（每节点 96 核、12×96GB DDR5、20×30.72TB PCIe 5.0×4 SSD、2×400Gbps RDMA NIC）一天内聚合读带宽平均 0.96 TiB/s、峰值 4.67 TiB/s，写平均 0.25 TiB/s、峰值 3.23 TiB/s；300 节点专用实例存约 100 PiB KVCache，读平均 6.3 TiB/s（峰值 10.8 TiB/s）、写平均 530 GiB/s（峰值 858 GiB/s）、读延迟中位数 14.7 ms。
- 构建产物：C++ 组件在 `build/bin/`（`storage_main`、`meta_main`、`mgmtd_main`、`admin_cli`、`hf3fs_fuse_main`、`hf3fs_fuse_ro_main`、`gc_worker_main`、`ec_worker_main`、`meta_cache_directory_main`、`monitor_collector_main`），Rust 二进制（`hf3fs-webui`、`trash_cli`、`trash_cleaner`）在 `build/cargo-target/<profile>/`。

## 安装方式（照 README 记录，需用户确认后才装，勿自行执行）

这是源码构建+集群部署型项目，没有一键安装包。目标主机要求 x86_64 支持 SSE4.2 与 AVX2，或 ARM64 为 ARMv8-A 带 LSE。

取源码（clone 后拉子模块）：
```sh
git submodule update --init --recursive
```

构建环境二选一：
- Docker（推荐）：仓库带可复现的 Ubuntu 24.04 构建环境 `docker/Dockerfile.build-env`（clang-18/lld-18、CMake、Ninja、Meson、Rust 1.100.1、uv、nasm 及系统库）：
```sh
docker build -f docker/Dockerfile.build-env -t 3fs-build-env:dev docker
docker run --rm -it -v "$PWD":/workspace -w /workspace 3fs-build-env:dev bash
```
- 原生（Ubuntu 24.04）：装 `docker/Dockerfile.build-env` 里列的包或等价物；要点为 Clang/LLVM 18、CMake 3.25+、Ninja 或 Unix Makefiles、Meson、make、autotools、pkg-config、Git、python3-dev、nasm（x86_64）、Rust 1.95+（构建镜像用 1.100.1）。configure 时 CMake 自动下载锁定的 Boost 1.83.0 与 FoundationDB 客户端包（测试构建还下 `fdbserver`/`fdbcli`），libfuse、Apache Arrow、（需要时）libpqxx 也在构建期下载编译；离线/镜像构建用 `-DHF3FS_BOOST_URL`、`-DHF3FS_FDB_ROOT` 或 `-DHF3FS_FDB_RELEASE_URL` 指定。

构建（完整 RelWithDebInfo + 测试、8 并行约需 32 GiB 内存与 60 GiB 空闲磁盘）：
```sh
jobs=8
cmake -S . -B build \
      -DCMAKE_CXX_COMPILER=clang++-18 -DCMAKE_C_COMPILER=clang-18 \
      -DCMAKE_BUILD_TYPE=RelWithDebInfo -DCMAKE_EXPORT_COMPILE_COMMANDS=ON \
      -DHF3FS_DEPENDENCY_BUILD_JOBS="$jobs" \
      -DHF3FS_SHUFFLE_METHOD=g++10
cmake --build build -j "$jobs"
```
内存不足把 `jobs` 降到 4 并用同一 `build/` 目录重跑两条 CMake 命令复用已完成工作；不要测试加 `-DBUILD_TESTING=OFF` 省磁盘。`cmake --install build --prefix <dir>` 把二进制、捆绑的 `libjemalloc.so.2`/`libfdb_c.so` 与默认配置装到专用前缀（如 `/opt/hf3fs`，默认 `build/install`；避免 `/usr` 或 `/usr/local`，以免捆绑库与 `fusermount3` 遮蔽系统包）。`CMakePresets.json` 另有 `release`/`dev`/`asan`/`tsan` Ninja preset（`release` 关测试）。

组件运行时镜像：
```sh
docker/build-components.sh --build-dir build --tag dev
```
可加组件名只构建子集（如 `storage trash-cli`），`--base-image`/`--registry`/`--push` 定制基础镜像与发布；在构建容器内（无 Docker CLI）先 `docker/collect-runtime.sh --build-dir build --output runtime` 收集，再到 Docker 主机 `docker/build-components.sh --runtime-dir runtime --tag dev`。组件镜像不含 FoundationDB：容器化部署另跑官方 `foundationdb/foundationdb` 镜像，版本与 `cmake/FoundationDB.cmake` 锁定一致（x86_64 为 7.1.11、ARM64 为 7.3.68），共享同一 `fdb.cluster` 文件。

以上命令只记录：clone、拉子模块、Docker 构建、系统包安装、集群部署都须用户确认后才做，不自行执行。

## 核心用法

1. 先选部署路线（README Configuration and deployment 段）：Filesystem demo（FUSE 挂载试两种文件布局）、KVCache demo（链复制与纠删码读写值）、Docker and Docker Compose（组件容器 + 单机 `docker/docker-compose.yml` demo）、systemd deployment（裸金属 systemd 管理）、Grafana dashboards（ClickHouse 监控）。单机体验从 demo/Compose 入手，不要直接上生产拓扑。
2. 配置：`cmake --build build --target dump-config -j 8` 重新生成 `configs/` 下完整默认配置；多主机布局看 Data Placement 文档；`monitor_collector` 的 ClickHouse 指标表用 `deploy/sql/monitor_tables.sql` 初始化。
3. 常用 CMake 选项（`cmake/Options.cmake` 定义全部，configure 时 `-DNAME=value`）：`BUILD_TESTING=OFF` 跳测试；`HF3FS_BUILD_BENCHMARKS=ON`/`HF3FS_BUILD_TOOLS=OFF` 开关基准与工具；`HF3FS_DEPENDENCY_BUILD_JOBS=<n>` 依赖构建并行度（默认 CPU 数、上限 48）；`HF3FS_ENABLE_LTO=ON` 开 ThinLTO（默认关）；`HF3FS_SANITIZER=OFF|ASAN|MSAN|UBSAN|TSAN`；`HF3FS_ALLOCATOR_MODE` 保持 `DEFAULT`（C++ SDK 要求）；ccache 用 `-DCMAKE_C_COMPILER_LAUNCHER=ccache -DCMAKE_CXX_COMPILER_LAUNCHER=ccache`。
4. `HF3FS_SHUFFLE_METHOD`（`g++10` 默认 / `g++11` / `stdshuffle`）：不同 `std::shuffle` 实现构建的二进制可能不兼容；已有集群匹配部署时的算法，新集群选 `g++10` 或 `g++11` 并此后所有构建保持一致。
5. 开发/测试命令：单测 `cmake --build build --target test_monitor_collector -j 8` + `ctest --test-dir build --output-on-failure -R test_monitor_collector`；全量 `ctest --test-dir build --output-on-failure`；Rust `cargo test --workspace`；格式化 `cmake --build build --target format` / `check-format`（需 clang-format-18）；clang-tidy 目标同理。
6. 压测挂载点用 README 链接的 USRBIO fio engine；客户端接入（原生/PyUSRBIO/KVCache SDK/Blob KV）查对应文档，不要编造 API。

## 注意事项/限制

- 硬件前提：SSD + RDMA 网络 + 大内存构建机（完整构建约 32 GiB RAM / 60 GiB 磁盘）；集成与端到端测试可能需要 RDMA、FoundationDB、FUSE、纠删码库、本地 PostgreSQL 测试库、`io_uring`（容器默认 seccomp 会拦相关 syscall，须自定义 profile 或对一次性测试容器放宽）。
- 默认分支是 `vnext`：EC 与 KVCache 客户端是相对 `main` 的新增，选分支前先确认要哪条线，文档与行为以所选分支为准。
- 构建期会从网络下载 Boost、FoundationDB、libfuse、Arrow 等依赖；离线环境须预先备好镜像源参数。
- 容器内构建的二进制在宿主机直跑要求宿主机 glibc/系统库与 Ubuntu 24.04 兼容，否则在容器内跑或原生构建。
- 性能数字是 DeepSeek 生产集群口径（硬件规格见上），小规模部署达不到同量级，不要当选型保证。
- README 未覆盖的部署参数、配置字段与客户端 API 查 `docs/`、`src/` 组件文档与论文，不要凭记忆补。
