# XXX笔记

## 参考用书

- 作者, _书名_, 版本, 出版社, 年份.

## 文档结构

```bash
./
├── assets # 封面图片
│   └── 瑞鹤图.png
├── contents
│   ├── appendix # 附录
│   │   ├── appendixA.typ # 定义/定理等速查表
│   │   └── appendixB.typ # 符号表
│   └── chapters # 正文
│       ├── chapter01.typ
│       ├── chapter02.typ
│       └── chapter03.typ
├── main.pdf
├── main.typ # 主文件
├── README.md
└── utils 
    ├── utils.typ   # 工具函数
    └── symbols.typ # 自定义符号
```

## 编译文档

0. 下载 `typst` 编译器

   请参阅[官方仓库](https://github.com/typst/typst)的说明

1. 下载字体（可选）

   请前往[官方仓库 release](https://github.com/lxgw/LxgwWenKai)下载

2. 编译

   在终端中运行以下命令

```bash
make        # typst 后台 watch，热更新
make done   # 关闭热更新
make build  # 编译
```

3. 阅读

   编译产生的文档默认名为 `main.pdf`
