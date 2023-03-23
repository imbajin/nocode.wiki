> Welcome to the nocode wiki! Here we introduce some useful action skills

## 前言

众所周知, 现在 GitHub 的 Action 功能非常强大, 不仅能提供 Free 的多平台/架构/版本的云环境, 还能组合/结合各种不同 action 模块使用, 优点不言而喻.
不过随着功能的加强, 它的复杂性也不可避免的大幅增加, 有许多容易过时/摸不着头脑的设定需要了解, **官方文档**作为第一参考没有问题, 这里主要是补充

## 内置变量

`GitHub Action` 内置了一些系统变量, 并不需要/也不允许用户自定义设置, 例如:
- [github.token](https://docs.github.com/zh/actions/security-guides/automatic-token-authentication)
- xx

#### github.token

由于历史设定, 我们可以在官方建议的配置中看到几种写法, 初见可能很晕, 有以下几个
1. GITHUB.TOKEN (全大写)
2. github.token (全小写)
3. `${{ secrets.GITHUB_TOKEN }}` (完整/严谨引用)

注: `secrets.*`前缀基本代表你当前仓库的`settings`中配置的 k-v 对, 其中 `GITHUB_` 前缀开头的是官方内置, 不允许用户使用相同前缀命名

