可能的原因：Post请求会刷新页面，导致初始的post请求报文被刷掉了
解决方法:**需要选中Preserve log**
A reason: Post request may refresh the page which will lead to flush of previous capturing.
Solution: **Check "Preserve log" mostly at the second row under developer tools->Network tab **
