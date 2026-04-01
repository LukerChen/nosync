# 苹果系统如何禁止iCloud同步`node_modules` `.git`等文件


## 如果你使用的是zsh终端

- 编辑zsh终端配置 `~/.zshrc` 添加nosync函数

```bash
nosync() {
  local dirs=(node_modules vendor dist .git .svn .idea .vscode .well-known .cloudbase .claude .kilocode)

  # 有参数就用参数
  if [ "$#" -gt 0 ]; then
    dirs=("$@")
  fi

  for d in "${dirs[@]}"; do
    if [ -e "$d" ]; then
      xattr -w com.apple.fileprovider.ignore#P 1 "$d"
      echo "✔ 已处理: $d"
    else
      echo "✘ 不存在: $d"
    fi
  done
}
```

## 如果你使用的是fish终端

- 编辑fish终端配置 `~/.config/fish/config.fish` 添加nosync函数


```bash
function nosync
    set dirs node_modules vendor dist .git .svn .idea .vscode .well-known .cloudbase .claude .kilocode

    # 如果有参数，用参数替换默认目录
    if test (count $argv) -gt 0
        set dirs $argv
    end

    for d in $dirs
        if test -e $d
            xattr -w com.apple.fileprovider.ignore#P 1 $d
            echo "✔ 已处理: $d"
        else
            echo "✘ 不存在: $d"
        end
    end
end
```

- 使之生效

```bash
source ~/.config/fish/config.fish
```

## 如何使用

```bash
#进入相应目录，执行nosync命令即可
nosync #默认参数
nosync test1 test2 test3 #自定义目录参数
```
