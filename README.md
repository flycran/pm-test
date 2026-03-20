# 描述
项目用于测试不同package manager在workspace模式下，lock文件的行为对比

> 测试了npm、yarn、pnpm、bun四种package manager

```bash
npm install
yarn install
pnpm install
bun install
```

# 结论

不管哪种包管理器，lock文件都只在workspace根目录下生成，子包中不会生成lock文件。其中只有pnpm会在子包中创建node_modules目录。
