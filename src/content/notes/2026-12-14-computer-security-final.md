---
title: Final
titleEn: Final
description: 每年、每个班的期末范围可能不太一样。这篇只按我们今年的范围整理，看的时候以你自己那年的 scope 为准。
descriptionEn: Final scopes are not always the same from year to year, or from section to section. This note follows our scope this year. Use your own year's scope as the guide.
type: note
attachments:
  - label: PDF
    file: /uploads/computer-security-final.pdf
grade: year-4
semester: fall
course: computer-security
date: 2026-12-14
order: 3
published: true
---

每年、每个班的期末范围可能不太一样。下面只按我们今年的 practice 范围归类：古典密码里的 Vigenère 和 Playfair，现代密码里的 AES，非对称里的 RSA 和 DH。DES 算在期中。看的时候以你自己那年的 scope 为准。

## Practice based question
### Classical Ciphers
#### Vigenere cipher
维吉尼亚密码是一个 **多重凯撒密码**。 明文的每个字母根据关键字中的不同字母进行不同的偏移  

<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/42556572/1789349954139-c54f2917-10c8-4aff-bd00-99d35498e093.png)

+ 密钥是一个长度为 n 的字母序列
+ 明文长度为 m
+ 密钥重复使用直到覆盖整个明文

<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/42556572/1789349998413-cf884b9f-1bb5-4e3c-b906-9bf686ef9e7e.png)

例，

+ 明文：ATTACKATDAWN
+ 密钥：LEMON
+ 重复密钥：LEMONLEMONLE
+ 用公式 C = (P + K) mod 26
+ 得到密文：**LXFOPVEFSNHR**

**密钥空间  **在密钥长度确定的情况下：

+ Vigenère 的密钥空间取决于密钥长度 n，大小为：  26<sup>n</sup>
+ 因为密钥是由 **n 个字母组成**，每个字母有 **26 种选择**。

#### Playfair
**① Rule 1：重复字母 → 插入 X**

<font style="color:rgb(0,0,0);">Repeating plaintext letters that are in the</font>**<font style="color:#DF2A3F;"> same pair </font>**<font style="color:rgb(0,0,0);">are separated with a filler letter (X).</font>

**<font style="color:rgb(0,0,0);">注意</font>**<font style="color:rgb(0,0,0);">：如果不在同一个 pair 中，那么不需要 fill X</font>

**② Rule 2：同一行（Row）**

如果两个字母在同一行 → 各自替换为**<font style="background-color:#FBDE28;">右边</font>**的字母（循环）：

**③ Rule 3：同一列（Column）**

如果两个字母在同一列 → 各自替换为**<font style="background-color:#FBDE28;">下面</font>**的字母（循环）：

**④ Rule 4：矩形规则（Rectangle Rule）**

既不同行也不同列 → 形成一个矩形： 每个字母替换为 **<font style="background-color:#FBDE28;">同一行、对方的列</font>** 的字母。

解密，反之。

<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/42556572/1789351406305-e68635e3-baa1-4792-b4b3-2bb5f7e22002.png)



### Modern Ciphers
#### DES - Midterm

今年期末稿里 DES 只标了 Midterm，没有再写步骤。计算过程在 [Modern Cryptography – Part 1](/zh/posts/2026-09-18-modern-cryptography-part-1/)。
#### AES ( Advanced Encryption Standard)
高级加密标准，用来替换 DES

20 世纪 90 年代末公开评选，最后选中的算法叫 **Rijndael**，读音像 Rain Doll。  

它和 DES 一样，是 **iterated block cipher**，同一套步骤重复很多轮。它 **not a Feistel cipher**。DES 把一块拆成左右两半、只改其中一半；AES 每一轮把整块 16 个字节都处理。  

<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/42556572/1796957377513-24e99074-83c1-4349-89c7-0c2886ec0eb4.png)

密钥越长，轮数越多。

每一轮四步：  

| **步骤** | **层** | **在干什么** |
| --- | --- | --- |
| ByteSub | nonlinear layer | 每个字节换成另一个字节 |
| ShiftRow | linear mixing layer | 每一行循环左移 |
| MixColumn | nonlinear layer | 每一列内部混合 |
| AddRoundKey | key addition layer | 和这一轮的子密钥做异或 |


假设初始字节以及密钥长度都为 128 bits；最后一轮没有列混合；

 <!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/42556572/1796958397081-5f0d4627-30b7-4c0a-9fd6-b8ed565b1fb3.png)

<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/42556572/1796958993651-35c835a5-1c3d-4e2a-925d-3fb8eba08374.png)

+ 初始变换：明文 + 密钥 进行**异或**操作

<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/42556572/1796957507500-e5c1b1fa-4815-4150-98b9-05fcc9b1f159.png)

 128 位先排成 4×4 的字节方阵，再进入这四步。  

<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/42556572/1796957602194-db3e4731-b340-4200-aedc-4062b2f80c69.png)

 这张表是非线性的，但可以反查，所以解密做得到。  

<u>主要作用</u>：通过 S - Box，实现一个字节到另一个字节的**映射**。

（行，列）

<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/42556572/1796958661845-118d1970-e050-4a7b-b39c-9b840f71c4db.png)



**行移位**：

<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/42556572/1796957650983-c4a13317-227a-4778-925b-49365f450320.png)

**Cyclic shift rows.** 每一行循环左移，移出去的字节补到这一行末尾。

<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/42556572/1796957683514-06cfc977-7290-4461-8ec1-b9516bd17f7b.png)

解密就往反方向移同样的格数。



**列混合（MixColumn）**：将输入的 4*4 矩阵左乘一个给定的 4*4 矩阵（fixed）

<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/42556572/1796957729688-5885bc1e-b0a8-48e2-914c-2bb609ac5601.png)

列混合：<!-- 这是一个链接，标题为：https://www.bilibili.com/video/BV1MU4y1R78n/?spm_id_from=333.337.search-card.all.click&vd_source=2687d1ab750bd82e98a0a5e017fbdbf0 -->
[https://www.bilibili.com/video/BV1MU4y1R78n/?spm_id_from=333.337.search-card.all.click&vd_source=2687d1ab750bd82e98a0a5e017fbdbf0](https://www.bilibili.com/video/BV1MU4y1R78n/?spm_id_from=333.337.search-card.all.click&vd_source=2687d1ab750bd82e98a0a5e017fbdbf0)



**轮密钥加 AddRoundKey**，与轮密钥进行**异或**相加：

子密钥在10轮中进行**密钥扩展**，得到轮密钥；

<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/42556572/1796957774552-0d6ff446-39d1-44b1-8e18-1ce750634438.png)

**密钥扩展（是否是 4 的倍数）**：

1. 不是 4 的倍数：

i，从 0 开始标号为第 1 列，然后依次排序。

<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/42556572/1796959200987-7a7c9d6f-a6e3-4ed7-8715-19be5b969421.png)

如，W<sub>5 </sub>= W<sub>1</sub> 异或 W<sub>4</sub>

2. 是 4 的倍数：

<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/42556572/1796959285806-f0d6bfc4-fa86-44e8-b515-892a9fcd04f2.png)

    1. **字循环：**左移 1 个 字节。即，[ b<sub>0</sub>,b<sub>1</sub>,b<sub>2</sub>,b<sub>3</sub>] -> [b<sub>1</sub>,b<sub>2</sub>,b<sub>3</sub>,b<sub>0</sub>]

<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/42556572/1796959454559-5be17bdd-540e-4fd7-b8b9-59ae462cdb13.png)

    2. **字节代换**：对于自循环的结果用 S- box 进行字节代换。

<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/42556572/1796959564500-25f42159-500a-4d6c-b74d-b2c11515e712.png)

    3. **轮常量异或**：将前两步后得到的结果与轮常量（给定）进行异或

第 n 列，为第 n 轮

   <!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/42556572/1796959680299-4985ca3a-ff9c-4748-83ca-481bfc6e2806.png)

<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/42556572/1796959846693-6d1e5f6d-d2f0-4ec6-abb0-60c67507fb7b.png)

### Asymmetric 非对称 key cryptography
#### RSA
**<u>知识点铺垫</u>****：**

1. **Modulo Arithemtic 取余**（congruence 一致性）

<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/42556572/1796950391849-5ce6101c-4c10-48e3-b3fa-6746a51aae61.png)

2. **Relatively Prime Numbers 互素**。

**Two numbers are relatively prime if** gcd⁡(a,b)=1。两个数互素，就是除了 1 没有别的公约数。gcd⁡(5,96)=1，所以 5 和 96 互素。  

3. **Modulo Inverses 逆元**。

 互素时才有乘法逆元  

<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/42556572/1796950584917-3047c512-a8e3-409b-b2cc-4bcfe2f4e3a0.png)

4. **Euler's Theorem 欧拉函数：**为什么解密能回到原文

  <!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/42556572/1796951239146-18e354ed-494b-4644-a99c-a08fa410fb36.png)

    <!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/42556572/1796951227476-2553b686-c26d-4b1c-b311-870fed8291dd.png)



**<u>RSA 怎么用</u>****？**

<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/42556572/1796952026857-bdc0cf5a-61ff-46c6-abd4-31b096a69bca.png)

<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/42556572/1796952058239-5e2e066b-670a-42ab-862d-e7fcaba3fbf3.png)<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/42556572/1796952085617-5f0996b6-f8f4-4880-b943-4038a47f6fbf.png)

+ **选e，找互素**。**<font style="color:#DF2A3F;">只试素数 3、5、7、11、13。</font>**用 ϕ(n) 去除它：余数是 0 就换下一个，余数不是 0 就用这个

        <!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/42556572/1796952878422-c2fed05a-5282-4227-9a52-0b57fe08503e.png)

+ **选d，先算 kϕ(n) + 1, 找出 kϕ(n) + 1 中，除以 e，可以整除的那个解，即为 d**。

<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/42556572/1796953214165-6d9f76d3-52dc-4a6d-832c-2d7f04635dfc.png)

<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/42556572/1796953554760-2ae69197-e6cf-45dc-886b-0a8a9ebd2947.png)

#### DH-Key
The purpose of the algorithm is for key exchange. DH 是公钥分配方案，用来协商后面加密用的那把共同密钥。

Cannot be used to exchange an arbitrary message. 它不能把任意明文 M 加密发出去。

Its effectiveness depends on the difficulty of computing discrete logarithms. 安全性靠离散对数难算。已知底数和结果，反推指数很难。

<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/42556572/1796954998363-b521bdde-94ec-480c-90eb-56819b0d3e21.png)<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/42556572/1796955006065-6cf55758-553c-4e22-bcdf-ac66a40e18ab.png)

 <!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/42556572/1796956679325-f1060d7f-17ec-4aca-8e48-94e5b8d5486a.png)

  <!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/42556572/1796956713659-24668899-fd4b-4017-a3d2-30674639046e.png)

  <!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/42556572/1796956870681-70e183ac-52eb-4917-94b5-10baf290bce1.png)
