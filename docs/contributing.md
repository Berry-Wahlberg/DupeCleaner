# 贡献指南

感谢您对本项目的兴趣！我们欢迎社区的贡献，无论是代码、文档还是bug报告。

## 贡献流程

### 1. 环境设置

1. **克隆仓库**：
   ```bash
   git clone https://github.com/your-username/dupecleaner.git
   cd dupecleaner
   ```

2. **安装依赖**：
   ```bash
   # 安装前端依赖
   cd ui
   pnpm install
   
   # 安装后端依赖
   cd ..
   cargo build
   ```

### 2. 开发流程

1. **创建分支**：
   ```bash
   git checkout -b feature/your-feature-name
   ```

2. **开发功能**：
   - 遵循项目的代码风格和命名规范
   - 确保代码质量和性能
   - 为新功能添加测试（如果适用）

3. **提交代码**：
   ```bash
   git add .
   git commit -m "feat: add your feature description"
   ```

4. **推送分支**：
   ```bash
   git push origin feature/your-feature-name
   ```

5. **创建PR**：
   - 在GitHub上创建Pull Request
   - 描述您的更改和实现细节
   - 确保所有测试通过

### 3. 代码规范

- **Rust代码**：遵循Rust官方风格指南，使用`cargo fmt`格式化代码
- **TypeScript/React代码**：遵循项目的ESLint配置，使用`pnpm lint`检查代码
- **提交信息**：使用语义化提交信息格式

### 4. 报告问题

如果您发现bug或有功能请求，请在GitHub上创建issue：

1. **Bug报告**：
   - 描述问题的详细步骤
   - 提供系统环境信息
   - 附上相关的错误信息和日志
   - 如果可能，提供复现步骤

2. **功能请求**：
   - 描述您希望添加的功能
   - 解释为什么这个功能对项目有价值
   - 如果可能，提供实现思路

### 5. 文档贡献

- 改进现有文档
- 添加新的文档内容
- 翻译文档（如果适用）

## 开发工具

- **编辑器**：推荐使用VS Code或Zed，项目包含相应的配置文件
- **包管理器**：使用pnpm管理前端依赖
- **构建工具**：使用Vite构建前端，使用Cargo构建后端
- **代码质量**：使用Biome进行代码质量检查

## 注意事项

- 确保您的更改不会破坏现有功能
- 遵循项目的架构和设计模式
- 尊重其他贡献者的工作
- 保持沟通渠道畅通，及时回复评论和反馈

感谢您的贡献！