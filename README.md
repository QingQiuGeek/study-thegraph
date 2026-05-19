# study-subgraph 目录说明

```bash
study-subgraph/
├─ abis/                       # 合约 ABI 目录，供 The Graph 识别事件和参数
│  └─ WETH9.json               # WETH9 合约 ABI 文件
├─ build/                      # graph build 后生成的构建产物目录，一般不手动修改
│  └─ schema.graphql           # 构建阶段复制/产出的 schema 文件
├─ generated/                  # graph codegen 自动生成的类型目录，一般不手动修改
│  ├─ schema.ts                # 根据 schema.graphql 生成的实体类型
│  └─ WETH9/                   # 根据 ABI 生成的合约事件/方法类型
│     └─ WETH9.ts              # WETH9 的事件和合约类型定义
├─ src/                        # mapping 源代码目录，负责处理链上事件
│  └─ weth-9.ts                # WETH9 事件处理逻辑，接收链上事件，把事件写入实体
├─ tests/                      # Matchstick 测试目录，用于测试 mapping
│  ├─ weth-9.test.ts           # WETH9 mapping 测试文件
│  └─ weth-9-utils.ts          # 测试辅助函数，用于构造模拟事件
├─ docker-compose.yml          # 本地 graph-node / IPFS / Postgres 调试环境配置
├─ networks.json               # 网络和部署信息记录文件
├─ schema.graphql              # GraphQL 实体定义文件，决定最终可查询的数据结构，可自定义新增实体、新增修改实体字段
├─ subgraph.yaml               # Subgraph 主配置，定义链、合约地址、事件、handler
```

## 常用命令

```bash
graph init
npm run codegen
npm run build
graph auth
npm run deploy xxx
```
