# [HOME HERE](https://developer.apple.com/apple-pay/)

----------------------------------------------------
# -[Apple Pay 入门](https://developer.apple.com/apple-pay/get-started/cn/)

## 概述
利用 Apple Pay，用户可以在您的 App 中轻松安全地购买实物商品和服务。客户更喜欢使用 Apple Pay，因为他们在购物时无需输入账单、送货和联系人详细信息。而且，Apple Pay 具有更高的安全性，能让客户和开发者安心使用。Apple 不会存储或共享客户的实际信用卡和借记卡卡号，因此商家和 App 开发者无需负责管理和保护实际的信用卡和借记卡卡号。 

由于具备这些优点，在按照推荐方式实施了 Apple Pay 之后，开发者的结账转换率提高为原来的 2 倍，结账时间也大幅缩短；而且，在整合了 Apple Pay 之后，客户的忠诚度和购买频率也都提高了。
### About Design
[Humen Guide](https://developer.apple.com/library/ios/documentation/UserExperience/Conceptual/MobileHIG/ApplePay.html)
### WHY SAFER?
[Apple Pay 的安全与隐私政策](https://support.apple.com/zh-cn/HT203027)
## 先决条件
* 通过付款处理机构或网关设置一个帐户。

* 通过“证书、标识符和描述文件”（“Certificates, Identifiers & Profiles”）注册一个商家 ID。

	[官方介绍](https://developer.apple.com/library/ios/ApplePay_Guide/Configuration.html#//apple_ref/doc/uid/TP40014764-CH2-SW1)


* 生成一个 Apple Pay 证书，用于加密和解密付款令牌。
	 [Apple Pay准备工作-申请MerchantID及对应证书详细图文教程](http://www.jianshu.com/p/2e5e45afc246)
	 
     [ApplePay申请MerchantID及证书配置](http://blog.csdn.net/shenguanhua/article/details/50772186)
* 在您的 App 中包括一个 Apple Pay 授权。

* 遵循“应用审核准则”的第 29 节中列出的要求。

* 遵循《App 审核准则》(“App Review Guidelines”)第 29 节中列出的要求。

## 支付供应商
强烈建议选择支持 Apple Pay 并提供 SDK 的支付供应商。您也可以提供自己的服务器端解决方案，以用于从您的 App 接收付款、解密付款令牌并与支付供应商进行互动。

* [CUP](http://en.unionpay.com/)
* [lianlianPay](https://apple.lianlianpay.com/OpenPlatform/)
* [payeasy](https://www.beijing.com.cn/product/ApplePay_ch.jsp)
* [yeepay](https://www.yeepay.com/applepay)
* [UMS](http://www.chinaums.com/static/ums2013/chinaums/app/download/applepay.html)

## 显示Apple Pay 按钮
如果设备已启用 Apple Pay，则您应该使用 PassKit 内提供的 API 来显示“用 Apple Pay 购买”按钮。
如果设备没有 Apple Pay，则您可以显示“设置 Apple Pay”按钮以代替“用 Apple Pay 购买”按钮，以便用户方便地设置 Apple Pay。或者，您也可以选择不显示 Apple Pay 按钮。
[PKPaymentButton](https://developer.apple.com/library/ios/documentation/PassKit/Reference/PKPaymentButton_Class/index.html#//apple_ref/occ/cl/PKPaymentButton)
## 显示付款单
![](https://developer.apple.com/apple-pay/images/figure-1-payment-sheet-cn.png)

## 付款令牌
在用户使用 Touch ID 和银行 PIN 码进行授权（必要时）后，您的 App 会从 PassKit 收到一个付款令牌。该付款令牌内含有完成付款交易所需的信息，包括设备特定的帐户编号、金额以及唯一的一次性密码。已加密的付款套装可由商家使用私有密钥证书来解密，也可由付款处理机构使用 SDK 替商家代为解密。
App 必须清楚表明自己只是一个中介方
![流程](https://developer.apple.com/apple-pay/images/figure-2-payment-flow-cn.png)
首先，App 会检查其是否支持 Apple Pay 作为付款方式。在本例中，App 需要与所选送货地址相应的邮政编码，以计算送货成本并更新应付的总金额。在用户完成付款授权后，您的 App 会通过 PassKit 从 Secure Element 收到一个付款令牌。

最后， App 会调用付款处理机构 SDK 中的相应 API，以将付款信息传送至付款处理机构，交由其处理。

### 支付流程分析
要理解 Apple Pay 的支付流程，其中最关键一点就是：Apple 不处理跟扣款相关的逻辑，它只负责支付信息的传递。Apple 通过 Touch ID 来验证银行卡卡持有者身份。实际的扣款行为则是发生在银联端，接入了 Apple Pay 的商户组织好 Apple 返回的支付信息，向银联发出扣款请求之后，该笔交易才会真正发生扣款。所以，商户还是要跟银联进行结算的，Apple Pay 只是提供了一种支付渠道。

Apple Pay 应用内支付流程如下

1. App 根据使用场景显示 Payment Sheet。
2. 用户选择需要进行支付的卡以及支付需要的个人信息后，进行指纹验证，之后根据情况，有些银行卡还需要输入卡对应的密码（PIN 码）
3. iOS 将支付相关信息发送到 Apple 的服务器，进行加密。然后通过回调函数将加密后的支付信息返回给对应 App。
4. App 在收到回调之后，将对应信息发送到自己的服务器。
5. 服务器在收到 App 发送来的支付信息后，对数据进行解密操作，提取其中需要的信息，组织银联接口报文，调用银联的接口，完成扣款

下面对过程中的关键地方做一些说明。

App 收到的 Payment sheet 回调信息中，包含了一个 PKPayment 的对象，该对象包含了所有跟 Apple Pay 支付相关所有信息。比如用户的手机号或者收货地址等等，其中最重要的就是 payment token，它的 paymentData 字段数据就是需要发送给服务器的内容。用户信息部分是明文的，而支付信息也就是 paymentData 部分则是被加密过的。

paymentData 的内容是 Json 格式的二进制流，服务器在收到这个数据之后进行解析，其中的 header.wrappedKey 是使用非对称加密算法加密过的对称秘钥。使用在苹果开发者后台配置 merchant 时的私钥进行解密，会得到这个对称秘钥。然后用这个对称秘钥对 data 字段所包含的加密数据进行解密，可以得到 Apple 返回的与支付相关的信息。此支付信息是加密过的，包含了用户支付的卡号和 PIN 码等信息，理论上只有银联才能解析出来真正的内容，我们作为商户是看不到具体信息的。服务器端需要将这些解密过的信息组织成银联所需的报文内容，然后调用银联的扣款接口，完成扣款。


调用银联接口时也有一些需要注意的事项。拿调用银联扣款接口举例，在组织好报文并调用银联接口发送给银联之后，银联的接口返回结果同时有同步和异步两种形式。注意：如果同步结果返回成功，说明银联成功收到并开始处理扣款请求，并不是代表扣款成功。扣款是否成功，是通过异步形式来通知的。扣款不成功的原因可能有很多，比如卡被冻结，PIN 码错误，余额不足等等。为了保证交易状态的准确，推荐的做法是这样：在调用扣款接口后，如果 3 秒内没有收到本次调用的异步结果回调，则使用银联的流水号，开始轮询银联的交易状态接口来确保拿到确切的交易结果。

# [ApplePay Programming Guide](https://developer.apple.com/library/ios/ApplePay_Guide/index.html#//apple_ref/doc/uid/TP40014764-CH1-SW1)

* Configuring Your Environment
* Creating Payment Requests
* Authorizing Payments
* Processing Payments

![](http://ww3.sinaimg.cn/large/9484b0ecgw1f2o83jz0z1j20te0lu3zc.jpg)


### [In-App Purchase](https://developer.apple.com/library/ios/documentation/NetworkingInternet/Conceptual/StoreKitGuide/Introduction.html#//apple_ref/doc/uid/TP40008267-CH1-SW1)--了解
![](http://ww4.sinaimg.cn/large/9484b0ecgw1f2o7itx0u5j212q0mwac2.jpg)

# Plus
1. [Apple Pay接入详细教程](http://www.cocoachina.com/ios/20160226/15443.html)
2. [Apple Pay强势来袭，开发者应做的事情](http://www.cocoachina.com/ios/20160219/15345.html)
3. [Apple Pay 应用内支付流程分析](http://www.cocoachina.com/ios/20160223/15378.html)


