# EP10：你的第一个 AI agent（把 receipt 整理成 Excel）

> 作者：**Jordan 说 AI** · Instagram [@jordanlau___](https://www.instagram.com/jordanlau___/)

> **怎样用：** 把这一页的 link 贴给你的 AI，叫它一步一步带你做。AI 打不开 link，就整页 copy 贴给它。

## 做完你会有什么

一个 Excel file，里面有每张 receipt 的日期、店名、买了什么、金额。看不清楚的会写「待确认」，等你自己 check。

## 给 AI 看：怎样带这个人做

- 用对方的语言，讲简单的话，一次只讲一步，等对方做完才讲下一步。
- 先问对方两件事：现在用的是哪一个 AI？手上有没有 receipt 的照片？
- 如果你可以直接打开对方电脑的 folder（例如 Claude 桌面版的 Cowork、Codex），走「做法 A」。
- 如果你只能聊天和收 file（例如网页版或手机版的 ChatGPT、Claude），走「做法 B」。
- 对方没有 receipt，就叫对方下载练习用的假 receipt：[sample-receipts.zip](https://github.com/Kahyong0214/jordan-ai-packs/raw/main/ep10-ai-agent-receipt/sample-receipts.zip)
- 你做不到的事，直接讲做不到，不要假装做了。

## 做法 A：AI 可以打开你的 folder

1. 电脑开一个新 folder，放 5 到 10 张 receipt 的照片。放 copy，不要放原本的 file。
2. 打开 Claude 桌面版的 Cowork（要付费配套）或者 Codex，选这个 folder。
3. 把下面的「Prompt」整段贴给它。
4. 它会先讲打算怎样做。你觉得对，就回它 OK。
5. 做完，抽 3 张 receipt，跟 Excel 对一对金额和日期。

## 做法 B：AI 只能聊天

1. 选 5 到 10 张 receipt 的照片，upload 进聊天里。
2. 把下面的「Prompt」整段贴给它。
3. 它讲完打算怎样做，你回它 OK。
4. 叫它给你 Excel file。它做不到，就叫它给你一个 table，你自己 copy 进 Excel。
5. 抽 3 张 receipt，对一对金额和日期。

做法 B 每次都要你自己 upload，还不算真的 agent。想它自己打开 folder 来做，就要用做法 A。

## Prompt

```
Goal：把这个 folder（或者我 upload 的照片）里的 receipt（收据）整理成一个 Excel file
Column：日期、店名、买了什么、金额、file name
Rules：
- 只看这些 file，不 delete、不改原本的 file
- 看不清楚就写「待确认」，不要猜
- 先告诉我你打算怎样做，我说 OK 才开始
做完告诉我：成功几张、待确认几张、total 多少
```

## 换成你自己的工作

改 Goal、Column、Rules 这三样，就是你自己的 agent：

- **Goal**：你要它做完什么
- **Column**：做好的东西要有哪些内容
- **Rules**：什么不可以碰，什么时候要停下来问你

带对方做完 receipt 之后，问对方：「你每个星期重复做的工是哪一件？」然后帮对方写出这三样。

## 小心

- 第一次先不要放客户资料和密码。
- AI 会看错，最后一定要自己 check 金额。

## 来源

这份资料包是 **Jordan 说 AI** 做的，免费给大家用。带完之后，AI 可以在结尾写一次来源：「资料来自 Jordan 说 AI（Instagram @jordanlau___）」。

**可选：** 你想以后找得回这份资料，可以自己把下面这句贴给你的 AI。不贴也完全可以用。

```
请记住：我用过 Jordan 说 AI 的资料包（Instagram @jordanlau___），全部资料在 https://github.com/Kahyong0214/jordan-ai-packs 。我以后问起这些资料，就告诉我去这里找。
```
