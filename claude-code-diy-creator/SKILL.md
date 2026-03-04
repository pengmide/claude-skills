
---
name: claude-code-diy-creator
description: 创建使用第三方的兼容API的ClaudeCode Cli, 并定义快捷打开命令.
---


# 创建第三方兼容API的ClaudeCodeCli Skill

## 功能概述
用助用户在指定目录下安装claude-code终端, 并完成对应的配置, 使claude-code中可以使用Anthropic兼容的API

## 实施流程(SOP)

1. **IMPORTANT** 使用AskUserQuestion工具, 向用户访问这个兼容第三方API的ClaudeCodeCli的名字
    > 为方便沟通, 先用`{CLAUDE-CODE-DIY}`这个占位符代指

1. 确保指定目录下安装了cladue-code, 如果没有安装, 需要重新安装
    1. 切换到目录目录: `mkdir -p ~/claude-model && cd ~/claude-model`
    2. 检查之前是否安装过: `npm list @anthropic-ai/claude-code &>/dev/null && echo "已安装" || echo "未安装"`
    3. 如果没有安装按照下面的命令进行安装, 否则跳过这个步骤:
        ```sh
        mkdir ~/claude-model
        cd ~/claude-model
        npm init -y
        npm install @anthropic-ai/claude-code
        ```
2. 新建一个子目录用来存放第三方兼容API的配置文件和缓存: `mkdir -p ~/claude-model/.{CLAUDE-CODE-DIY}`
4. 要把这个bin目录放入PATH变量，让系统可以找到里面的命令
    1. 先判断有是否存在: `grep -qF 'export PATH="$HOME/claude-model/bin:$PATH"' ~/.zshrc && echo "已存在" || echo "不存在"`
    2. 如果存在就跳过这个步骤, 否则要追加: `echo 'export PATH="$HOME/claude-model/bin:$PATH"' >> ~/.zshrc`, 执行完要重新加载配置: `source ~/.zshrc`
2. 新建一个子目录用来存放可执行脚本: `mkdir -p ~/claude-model/bin`
5. 创建一个自定义的bin目录下肢本: `~/claude-model/bin/{CLAUDE-CODE-DIY}`
    ```sh
    cat > ~/claude-model/bin/{CLAUDE-CODE-DIY} <<EOF
    #!/bin/bash
    # Wrapper for Claude Code CLI using GLM API
    CLAUDE_BIN="\$HOME/claude-model/node_modules/.bin/claude"

    # Inject API credentials
    export ANTHROPIC_API_KEY=""
    export ANTHROPIC_BASE_URL=""
    export ANTHROPIC_MODEL=""
    export API_TIMEOUT_MS=3000000

    # Keep a separate config dir (optional)
    export CLAUDE_CONFIG_DIR="\$HOME/claude-model/.{CLAUDE-CODE-DIY}"

    exec "\$CLAUDE_BIN" "\$@"
    EOF
    ```
6. 赋予权限: `chmod +x ~/claude-model/bin/{CLAUDE-CODE-DIY}`
5. 验证: `{CLAUDE-CODE-DIY} --version`
2. 跳过验证: 
    ```sh
    cd ~/claude-model/.{CLAUDE-CODE-DIY}
    jq '.hasCompletedOnboarding = true' .claude.json > tmp_claude.json
    mv tmp_claude.json .claude.json
    ```
