---
title: 期中材料
titleEn: Midterm
description: 该内容为 mid-term 的知识点整理，按需使用~
descriptionEn: Notes pulled together for the midterm. Use what you need.
type: note
attachments:
  - label: PDF
    file: /uploads/digital-image-midterm.pdf
grade: year-4
semester: fall
course: digital-image-multimedia-processing
date: 2026-10-26
order: 1
published: true
---

### 分值占比
**<font style="color:rgb(45, 59, 69);">Date:</font>**<font style="color:rgb(45, 59, 69);"> Monday, 26 October 2026</font>

**<font style="color:rgb(45, 59, 69);">Time:</font>**<font style="color:rgb(45, 59, 69);"> 10:00 AM - 1:00 PM</font>

**<font style="color:rgb(45, 59, 69);">Venue:</font>**<font style="color:rgb(45, 59, 69);"> E1015</font>

**<font style="color:rgb(45, 59, 69);">Coverage:</font>**<font style="color:rgb(45, 59, 69);"> Chapters 1 - 2</font>

1. Short Q * 30 pts（包含2大题，每大题含4小题）
2. Coding Q *70 pts
    - 30 pts 短代码：one line/ few line
    - 40 pts 长代码：类似 assignment

### Short Q
#### **RGB 包含什么，如何 detect？**（w1, p30）
<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/42556572/1792138571101-da4c04ed-7a3e-49dc-bb60-8524f6064c20.png)

 一个 RGB 彩色图像 = 三张同样大小的灰度图像叠加  

```matlab
I = imread('image.png');

R = I(:,:,1);   % Red channel
G = I(:,:,2);   % Green channel
B = I(:,:,3);   % Blue channel
```

```matlab
figure;
imshow(R);
title('Red component');
```

注意：直接显示 `R`、`G`、`B` 时，它们通常显示成灰度图。亮的地方表示该颜色通道数值大。 所以，R 通道是**红色信息的灰度强度图**；R 通道也可以用红色着色显示。  

#### **Basic code for matlab - read, write, show**（w2, p7）
<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/42556572/1792139163739-df8affaa-0235-4a23-a5b1-90c683bbd05d.png)

| **<font style="color:rgb(26, 28, 31);">函数</font>** | **<font style="color:rgb(26, 28, 31);">作用</font>** |
| --- | --- |
| <font style="color:rgb(26, 28, 31);">imread</font> | <font style="color:rgb(26, 28, 31);">从电脑读取图像</font> |
| <font style="color:rgb(26, 28, 31);">imshow</font> | <font style="color:rgb(26, 28, 31);">在 MATLAB 窗口显示图像</font> |
| <font style="color:rgb(26, 28, 31);">imwrite</font> | <font style="color:rgb(26, 28, 31);">把处理后的图像保存到电脑</font> |


##### **How/when to change the data type?  e.g. Integer -> double**
把 `uint8` 转成 `double`，方便进行小数乘法和加法。否则直接对 `uint8` 运算可能出现整数截断或溢出问题。

#### Basic operater (if, else, for loop, while loop) (w2, p16-p18)
<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/42556572/1792230072559-55dd343d-4f24-4593-8884-04f17602d734.png)

<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/42556572/1792230104960-4900154e-f597-4b56-b16c-3f356e1da459.png)<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/42556572/1792230138830-d8e35d70-db3d-4f32-aab9-e679734e84db.png)<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/42556572/1792230161958-c9cd7052-3320-4513-b32a-9a3d4b0c2e4a.png)<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/42556572/1792230174081-75854c20-5b4b-4b04-8bff-81b6d7f816c0.png)<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/42556572/1792230182093-0a33f941-8dc5-4be9-88fc-71d5ca218b1f.png)

#### Define the function - make the structure correctly 
#### 会有一道题让你 writing a function. Structure 一定要对！
<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/42556572/1792230195372-c7ae59c4-9eb7-47b1-a49f-eecfe73626bf.png)

#### Image histogram - know about what it is? How to calculate? (w2, **p41-p46**)
<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/42556572/1792230274038-1f0aa32e-ebb9-4789-bffd-533c15fa1999.png)

图像直方图（Image Histogram）：统计不同亮度值分别出现了多少次。  

###### **灰度图像的直方图**
```plain
0   → 黑色
255 → 白色
中间值 → 不同深浅的灰色
```

直方图中：

+ 横轴：灰度值 `0–255`
+ 纵轴：该灰度值对应的像素数量

直方图可以大致反映图像的亮度和对比度：

+ 数据集中在**左侧**：图像中**暗像素较多**，整体偏暗。
+ 数据集中在**右侧**：**亮像素较多**，整体偏亮。
+ 数据集中在较窄范围：灰度变化小，图像对比度较低。
+ 数据分布范围较广：暗部和亮部都有，通常对比度较高。

###### 彩色图像的直方图
```plain
R histogram：红色分量的分布
G histogram：绿色分量的分布
B histogram：蓝色分量的分布
```

如果某个通道在较高强度处拥有大量像素，该颜色通常会在图像中比较突出。例如：

+ R 通道大量集中在高值区域：图像可能偏红；
+ G 通道较强：图像可能偏绿；
+ R、G、B 的值都比较接近：图像更接近灰色或白色。

不过，不能只看某一个最高峰判断颜色，还要综合比较三个通道的整体分布。

<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/42556572/1792240527187-0fcf1e34-a9a3-4fc2-bbe9-c3ea025fda39.png)

 灰度直方图就是统计每一种灰度值出现了多少次  

<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/42556572/1792240802852-453f561a-3a8a-4670-a3aa-3bc8e57c5439.png)<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/42556572/1792240547070-a85ac1dc-94ea-43c4-9cf1-8de12d4bc8e6.png)

###### 为什么 MATLAB 要加 1？
<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/42556572/1792240910657-4306f9f2-17f4-422b-8f88-1cad9e3e27b3.png)所以，

<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/42556572/1792240922655-33bf632f-1a49-4109-ba44-a674e69d5ac2.png)  

**MATLAB 多通道（Multi-Band）直方图函数**

主要用于计算灰度图或 RGB 图像每个通道的灰度分布

<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/42556572/1792241456478-ae4519fa-424c-4ea7-afc6-62b5596d486f.png)

#### PDF, CDF what? How to calculate?
<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/42556572/1792241502754-fa693570-2be3-4200-83da-2a7136bda728.png)

**PDF：归一化直方图**

原始直方图表示“有多少个像素”，而 PDF 表示“**某个随机像素具有某灰度值的概率**”。

<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/42556572/1792241515759-630cc578-6b69-4fb8-9ce2-2d0c6924b7c3.png)

CDF：累积分布函数  

<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/42556572/1792241547452-e38e693c-1d08-4f6f-8341-295eec0ed45e.png)<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/42556572/1792241561734-38f5848a-f1bc-4a55-a948-d966e8edc9f7.png)<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/42556572/1792241571318-171fdb64-5a4e-4bb6-895d-8f7ddd30c702.png)

PDF 是每个灰度值对应的概率

+ PDF：每个灰度值有多少概率

CDF 是从灰度 `0` 一直累加到当前灰度值

+ CDF：到当前灰度值为止，一共累积了多少概率

<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/42556572/1792243667120-d9f8685e-306a-444f-9efc-d5906c93b350.png)

#### Segmentation using thresholding (w2, p56) different threshold -> different segmentation
 使用阈值进行图像分割（Segmentation Using Thresholding）  

<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/42556572/1792243731854-562bec35-5883-42e0-b42e-869e6c5f8634.png)

** 阈值分割  **<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/42556572/1792243896285-38c7ef54-3f51-458a-96be-af0cebcdd2b0.png)

#### (w3, p2) Image Processing in Spatial Domain 两种 method 区别？purpose？single/ small neighborhood?
<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/42556572/1792243792014-67bbbde4-2f23-49f0-81a0-ad231df3a4b2.png)

空间域图像处理（spatial-domain image processing）可以分成两大类：**点运算和空间滤波 **

<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/42556572/1792244252857-bccaf159-cf4b-4a90-8a4c-afa4c92af59f.png)<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/42556572/1792244287758-7f0d705d-5d02-4e96-a0c2-1e759a9a91a1.png)<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/42556572/1792244297128-3bb8eaca-abf4-4f18-a48b-33617a09e68e.png)

| **<font style="color:rgb(26, 28, 31);">比较</font>** | **<font style="color:rgb(26, 28, 31);">点运算</font>** | **<font style="color:rgb(26, 28, 31);">空间滤波</font>** |
| --- | --- | --- |
| <font style="color:rgb(26, 28, 31);">使用的数据</font> | <font style="color:rgb(26, 28, 31);">当前一个像素</font> | <font style="color:rgb(26, 28, 31);">当前像素及其邻域</font> |
| <font style="color:rgb(26, 28, 31);">是否考虑周围像素</font> | <font style="color:rgb(26, 28, 31);">否</font> | <font style="color:rgb(26, 28, 31);">是</font> |
| <font style="color:rgb(26, 28, 31);">常见用途</font> | <font style="color:rgb(26, 28, 31);">灰度转换、对比度、阈值</font> | <font style="color:rgb(26, 28, 31);">降噪、模糊、锐化、边缘检测</font> |
| <font style="color:rgb(26, 28, 31);">你的作业例子</font> | <font style="color:rgb(26, 28, 31);">反色、Gamma变换</font> | <font style="color:rgb(26, 28, 31);">3×3与5×5中值滤波</font> |


#### Arithmetic operation (+=*/ etc.) 重点关注 code！
<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/42556572/1792244056428-88eb00fe-b6c1-4475-9a93-56dcdd21a6ab.png)

<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/42556572/1792244147538-fb93ab95-52c2-4ed7-81f3-1d1ee14eda2c.png)<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/42556572/1792244064546-4deec7e3-91dc-4eb6-a1c8-10f965d19ff6.png)

<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/42556572/1792244165152-03ef6d4e-2409-40a3-8e79-c16cb479b5af.png)

<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/42556572/1792244074021-f365c8a3-aee6-412d-a4b3-1ab966bb731b.png)

<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/42556572/1792244181026-88945534-5d35-49e3-ab05-f877c061206b.png)

#### (w3, p17) Recap: Histogram - change the histogram of image by point operation
 通过点运算，可以改变图像的灰度值，从而改变直方图  

<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/42556572/1792244196138-70114126-ff7b-4d89-ad28-8bd8728df8a5.png)

<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/42556572/1792244443350-f2b1a466-90a0-4f7a-9ba8-b98553873dae.png)<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/42556572/1792244460647-4f11ec51-034e-40a4-857f-4bbaa3e44ae8.png)

直方图只能告诉我们：每种灰度值有多少个像素。但它不能告诉我们像素在图像中的具体位置。

#### (w3, p20) Histogram/Contrast Stretching - the method to change the histogram
<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/42556572/1792244549745-5332ab6e-83be-46ce-84b8-361d2cbe47ee.png)

**对比度拉伸（Contrast Stretching）**：把集中在较窄范围内的灰度值映射到更宽的范围，使不同灰度之间的差距变大，图像细节更容易看清。

<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/42556572/1792244615227-d019fecb-d83f-4611-8025-0a744213aeaa.png)

<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/42556572/1792244714364-4b7e36cf-b719-4f8c-be9c-36689f2bf258.png)<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/42556572/1792244726134-7f5abe55-4e32-410b-85ea-398758f0597f.png)<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/42556572/1792244741005-b3f64872-227d-4407-9b46-96c7ab2a20f1.png)<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/42556572/1792244751438-642e8486-ceed-4007-a30e-c3a5bf73c4d9.png)<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/42556572/1792244763250-d07c1b5a-f921-4128-8634-c4b8890d378c.png)

 对比度拉伸没有增加新细节，而是把已有的灰度差异放大，让细节更容易看见。  

<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/42556572/1792244927835-f6aae540-953b-4112-9678-73e48a7e8b64.png)

MATLAB 图像处理工具箱中的 `**imadjust**`** 函数**。它可以实现对比度拉伸和 Gamma 变换。

<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/42556572/1792245016738-07ef3970-6afc-47c0-963f-5be81a4dbb3f.png)<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/42556572/1792245046150-47b468cf-d5f9-4888-87c6-c9e285128434.png)

<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/42556572/1792244953906-eeb9e521-65b6-45b8-9e79-da7f09253907.png)

`**gamma**`** 决定映射曲线的形状**：

```matlab
J = imadjust(I, [0.2 0.7], [0 1], 1);
```

```matlab
J = imadjust(I, [0 1], [0 1], 0.5);
```

```matlab
J = imadjust(I, [0 1], [0 1], 2);
```

#### (w3, p32) Histogram Equalization -how to calculate based on CDF &PDF
**直方图均衡化（Histogram Equalization）**

<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/42556572/1792245288164-b554e231-0a3b-4d3a-a4f3-4af7bd27f588.png)

+ 对比度拉伸需要人为指定参数，直方图均衡化则会根据图像自己的直方图**自动计算灰度变换**，不需要手动选择 `A` 和 `B`。
+ 直方图均衡化希望把灰度值尽可能分散到整个范围  

直方图均衡化使用图像的 **CDF（累积分布函数）**

<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/42556572/1792245222215-5046369b-bb1a-4bcd-9d31-fb8dc9e01ba5.png)<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/42556572/1792245233020-9cf37a16-c191-4a85-a2a8-924ceed3273e.png)<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/42556572/1792245251747-719c3c11-b7e0-46f4-8fca-396859acdfaa.png)<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/42556572/1792245395262-76cf4655-109f-40ad-8146-8a9c7d6cae2f.png)<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/42556572/1792245405157-a73c566f-a7df-435f-a696-a893dfe0f9f3.png)<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/42556572/1792245412170-853d3617-609c-4b70-a898-286645285566.png)

**SIVP toolbox** 的语法，SIVP 是 Scilab 的图像处理工具箱<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/42556572/1792245426923-09c03af2-1ac3-4a5b-89be-655d0712cc6d.png)

#### Spatial filtering - Process of convolution, How to calculate the convolution between image and mask? Different filters（eg. avergae filter etc.)
<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/42556572/1792245705128-f68e812c-12e8-464a-a519-1d486dc03384.png)<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/42556572/1792245715231-75e10de1-6318-40b6-ae2f-c7850c5187a1.png)<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/42556572/1792245724320-401636d6-67a7-419a-a0af-25ac446c63ce.png)<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/42556572/1792245751609-e09bc1cc-70c8-494e-9f53-ba90f22bf8b0.png)<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/42556572/1792245756997-96366610-4e46-4fb1-ac13-8c7995189853.png)<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/42556572/1792245765673-96ff39a5-1a45-4753-bb72-bfc331ac691c.png)<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/42556572/1792245772338-320f7697-5254-4832-9f00-5fc9c75dbb8a.png)<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/42556572/1792245793235-edd2443d-de5f-4ee4-a8b2-48f1c9e42b88.png)<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/42556572/1792245801607-a6b2552b-9da2-4792-9de4-17b494472c5d.png)<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/42556572/1792245811211-9c74f506-21f3-4cad-a311-e36dccc01b6e.png)<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/42556572/1792245817954-34f9570c-b643-4078-ba8d-b0c1bb79b875.png)<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/42556572/1792245829170-fa1784e8-466f-4d15-a751-bd1f5a32fd95.png)<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/42556572/1792245840294-67366477-426a-48bd-8ed7-acc554e40f4f.png)<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/42556572/1792245847399-8f56baa4-bd66-44dc-9a29-34e96f735585.png)<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/42556572/1792245853416-4955dd73-d11b-4769-82f0-16d2e21f2d51.png)<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/42556572/1792245862380-a48b2023-c06e-42a6-9513-004143532a89.png)<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/42556572/1792245887955-021a8a40-9717-4b7a-ae8b-f52eb56e165f.png)<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/42556572/1792245910724-96ca0773-8475-4fcd-8ba4-f3b271ef5161.png)<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/42556572/1792245916470-72f6ba56-60f6-46d0-8427-ca5ea89fd92d.png)<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/42556572/1792245925986-0c86a34e-036d-4fd5-9f4c-f7fdc9beca43.png)<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/42556572/1792245932212-7078a4ba-3725-4787-a986-8640aacb1be9.png)<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/42556572/1792245938069-31346953-f634-4ab2-b335-b70ffaee7744.png)<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/42556572/1792245947081-5b920fe8-76c4-481e-bdb2-8b4f0a515159.png)<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/42556572/1792245957065-af631ae5-663f-4184-89a6-a3326d53843c.png)<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/42556572/1792245963164-417fb3a4-8675-42a1-9002-92112b45b995.png)<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/42556572/1792245970691-b874d893-5342-437f-91f6-24d4175caad4.png)<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/42556572/1792245976513-0102f4cb-ab1a-41af-83f7-0edb6da30887.png)<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/42556572/1792245982660-8dabaab5-3f65-42b6-8b61-7970bf588866.png)<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/42556572/1792245988170-01584ae9-a68d-4eca-b33a-e73a87b16b2a.png)<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/42556572/1792245994391-8679eb87-3fae-4442-9c1c-24dd5327f3dd.png)<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/42556572/1792246001448-62481e11-7d75-4aef-aa85-fb49def4ddda.png)<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/42556572/1792246008244-b9dd1e11-ddfb-4f4e-8929-54a2a99eebfc.png)<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/42556572/1792246017342-af14d209-1147-472c-83ce-9bde0a221459.png)

#### edge detection (w4) - how to apply different edge detection method? Gradient using symmetric differences (p12)
<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/42556572/1792245630653-dd9793eb-2c29-4cef-a67f-cd6ccb8d81e6.png)

#### Flow chart of gradient  edge detection(p16)
<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/42556572/1792245666700-385e0b11-7380-4364-816f-1c02040e216f.png)

#### Sobel !!! Very common method. What? How to use it? (p13)
<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/42556572/1792245648920-5f559f7c-ab6b-4a38-9a6b-8a548ae9f909.png)
