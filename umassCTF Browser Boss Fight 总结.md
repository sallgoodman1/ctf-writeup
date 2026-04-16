# Browser Boss Fight 总结

## 题目类型

Web / 前端逻辑绕过

## 题目思路

这题的核心不是爆破 key，而是**识别浏览器前端在误导你**，然后通过抓包手动修改关键参数完成通关。

------

## 第一关：绕过前端改写的 key

首页只有一个输入框，看起来像是让你输入 key。
 但查看页面源码后可以发现，表单提交前有一段前端逻辑会把输入框内容强行改成固定值：

```
WEAK_NON_KOOPA_KNOCK
```

也就是说：

- 你在页面里输入什么都没用
- 浏览器真正提交给后端的始终是这个固定值

随后抓包查看 `POST /password-attempt` 的响应，发现返回头里有一条提示，大意是：

```
King Koopa, if you forget the key, check under_the_doormat
```

这说明真正的 key 不是前端改写后的那串，而是：

```
under_the_doormat
```

### 处理方式

使用 Burp 抓包，在 Repeater 里手动修改 POST 请求体，把：

```
key=WEAK_NON_KOOPA_KNOCK
```

改成：

```
key=under_the_doormat
```

提交后成功进入第二关。

------

## 第二关：修改 axe 参数

进入第二关后，页面是 Bowser 场景，并提示：

```
I removed the axe!
```

继续分析页面和相关资源后，可以判断这一关的关键点在 `axe`。
 通过抓包查看请求数据，发现可以对 `axe` 参数进行控制。

### 处理方式

直接在请求中把：

```
axe=true
```

提交后即可通过第二关，进入胜利状态并拿到 flag。