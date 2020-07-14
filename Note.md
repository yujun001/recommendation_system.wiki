Welcome to the recommendation_system wiki!
优点: 融入了attention思想，即在用户一次请求时，不同的候选item，激活的用户兴趣点的权重是不同的，即对应了不同的用户兴趣表征向量，更好的表达了用户兴趣的多样性，个性化更强。
缺点：没有融合Wide部分，即产生低阶特征的能力有限，导致模型记忆能力受损。只有Deep部分，bit-wise方式生成交叉特征，同一个特征向量中不同元素会交互，产生特征噪音（干扰），对模型的性能有一定的影响。 

# atx-style 一级标题

## 二级标题

###### 六级标题
Setext-style 一级标题
===

二级标题
---

### 引用快 
> 引用块段落一。
>
> 引用块段落二。
>> 内嵌引用块段落一。
>
> ### 引用块内的标题 

### 超链接
行内式 [博客](https://mazhuang.org "我的个人博客") 链接，带 title。

行内式 [GitHub](https://github.com/mzlogin) 链接。

引用式 [博客][1] 链接。

引用式 [GitHub][2] 链接，带 title。

[1]: https://mazhuang.org
[2]: https://github.com/mzlogin "我的 GitHub 主页"  


### 图片
![Alt text](https://mazhuang.org/favicon.ico "favicon") 


- 苹果
- 葡萄
- 榴莲

1. 苹果
2. 葡萄
3. 榴莲  


+ 榴莲

* 榴莲

```java
if (TextUtils.isEmpty(text)) {
    return null;
}
``` 

***

-----

- - -


| 编号  | 姓名（左） | 年龄（右） | 性别（中） |
| ----- | :--------  | ---------: | :------:   |
| 0     | 张三       | 28         | 男         |
| 1     | 李四       | 29         | 男         |