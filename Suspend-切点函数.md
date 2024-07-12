## 前言

在你使用 `@AndroidAopPointCut` 和 `@AndroidAopMatchClassMethod` 两种切面时，如果切入函数是 `suspend` 修饰的，你有两种切面处理类选择

- 1、不完全支持 `suspend` 的 BasePointCut 和 MatchClassMethod
- 2、支持 `suspend` 的 BasePointCutSuspend 和 MatchClassMethodSuspend


