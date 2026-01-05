---
title: 常見加密算法總結
category: 系統設計
tag:
  - 安全
  - 哈希算法
---

加密算法是一種用數學方法對數據進行變換的技術，目的是保護數據的安全，防止被未經授權的人讀取或修改。加密算法可以分爲三大類：對稱加密算法、非對稱加密算法和哈希算法（也叫摘要算法）。

日常開發中常見的需要用到加密算法的場景：

1. 保存在數據庫中的密碼需要加鹽之後使用哈希算法（比如 BCrypt）進行加密。
2. 保存在數據庫中的銀行卡號、身份號這類敏感數據需要使用對稱加密算法（比如 AES）保存。
3. 網絡傳輸的敏感數據比如銀行卡號、身份號需要用 HTTPS + 非對稱加密算法（如 RSA）來保證傳輸數據的安全性。
4. ……

ps: 嚴格上來說，哈希算法其實不屬於加密算法，只是可以用到某些加密場景中（例如密碼加密），兩者可以看作是並列關係。加密算法通常指的是可以將明文轉換爲密文，並且能夠通過某種方式（如密鑰）再將密文還原爲明文的算法。而哈希算法是一種單向過程，它將輸入信息轉換成一個固定長度的、看似隨機的哈希值，但這個過程是不可逆的，也就是說，不能從哈希值還原出原始信息。

## 哈希算法

哈希算法也叫散列函數或摘要算法，它的作用是對任意長度的數據生成一個固定長度的唯一標識，也叫哈希值、散列值或消息摘要（後文統稱爲哈希值）。

![哈希算法效果演示](https://oss.javaguide.cn/github/javaguide/system-design/security/encryption-algorithms/hash-function-effect-demonstration.png)

哈希算法的是不可逆的，你無法通過哈希之後的值再得到原值。

哈希值的作用是可以用來驗證數據的完整性和一致性。

舉兩個實際的例子：

- 保存密碼到數據庫時使用哈希算法進行加密，可以通過比較用戶輸入密碼的哈希值和數據庫保存的哈希值是否一致，來判斷密碼是否正確。
- 我們下載一個文件時，可以通過比較文件的哈希值和官方提供的哈希值是否一致，來判斷文件是否被篡改或損壞；

這種算法的特點是不可逆：

- 不能從哈希值還原出原始數據。
- 原始數據的任何改變都會導致哈希值的巨大變化。

哈希算法可以簡單分爲兩類：

1. **加密哈希算法**：安全性較高的哈希算法，它可以提供一定的數據完整性保護和數據防篡改能力，能夠抵禦一定的攻擊手段，安全性相對較高，但性能較差，適用於對安全性要求較高的場景。例如 SHA2、SHA3、SM3、RIPEMD-160、BLAKE2、SipHash 等等。
2. **非加密哈希算法**：安全性相對較低的哈希算法，易受到暴力破解、衝突攻擊等攻擊手段的影響，但性能較高，適用於對安全性沒有要求的業務場景。例如 CRC32、MurMurHash3、SipHash 等等。

除了這兩種之外，還有一些特殊的哈希算法，例如安全性更高的**慢哈希算法**。

常見的哈希算法有：

- MD（Message Digest，消息摘要算法）：MD2、MD4、MD5 等，已經不被推薦使用。
- SHA（Secure Hash Algorithm，安全哈希算法）：SHA-1 系列安全性低，SHA2，SHA3 系列安全性較高。
- 國密算法：例如 SM2、SM3、SM4，其中 SM2 爲非對稱加密算法，SM4 爲對稱加密算法，SM3 爲哈希算法（安全性及效率和 SHA-256 相當，但更適合國內的應用環境）。
- Bcrypt（密碼哈希算法）：基於 Blowfish 加密算法的密碼哈希算法，專門爲密碼加密而設計，安全性高，屬於慢哈希算法。
- MAC（Message Authentication Code，消息認證碼算法）：HMAC 是一種基於哈希的 MAC，可以與任何安全的哈希算法結合使用，例如 SHA-256。
- CRC：（Cyclic Redundancy Check，循環冗餘校驗）：CRC32 是一種 CRC 算法，它的特點是生成 32 位的校驗值，通常用於數據完整性校驗、文件校驗等場景。
- SipHash：加密哈希算法，它的設計目的是在速度和安全性之間達到一個平衡，用於防禦[哈希泛洪 DoS 攻擊](https://aumasson.jp/siphash/siphashdos_29c3_slides.pdf)。Rust 默認使用 SipHash 作爲哈希算法，從 Redis4.0 開始，哈希算法被替換爲 SipHash。
- MurMurHash：經典快速的非加密哈希算法，目前最新的版本是 MurMurHash3，可以生成 32 位或者 128 位哈希值；
- ……

哈希算法一般是不需要密鑰的，但也存在部分特殊哈希算法需要密鑰。例如，MAC 和 SipHash 就是一種基於密鑰的哈希算法，它在哈希算法的基礎上增加了一個密鑰，使得只有知道密鑰的人才能驗證數據的完整性和來源。

### MD

MD 算法有多個版本，包括 MD2、MD4、MD5 等，其中 MD5 是最常用的版本，它可以生成一個 128 位（16 字節）的哈希值。從安全性上說：MD5 > MD4 > MD2。除了這些版本，還有一些基於 MD4 或 MD5 改進的算法，如 RIPEMD、HAVAL 等。

即使是最安全 MD 算法 MD5 也存在被破解的風險，攻擊者可以通過暴力破解或彩虹表攻擊等方式，找到與原始數據相同的哈希值，從而破解數據。

爲了增加破解難度，通常可以選擇加鹽。鹽（Salt）在密碼學中，是指通過在密碼任意固定位置插入特定的字符串，讓哈希後的結果和使用原始密碼的哈希結果不相符，這種過程稱之爲“加鹽”。

加鹽之後就安全了嗎？並不一定，這只是增加了破解難度，不代表無法破解。而且，MD5 算法本身就存在弱碰撞（Collision）問題，即多個不同的輸入產生相同的 MD5 值。

因此，MD 算法已經不被推薦使用，建議使用更安全的哈希算法比如 SHA-2、Bcrypt。

Java 提供了對 MD 算法系列的支持，包括 MD2、MD5。

MD5 代碼示例（未加鹽）：

```java
String originalString = "Java學習 + 面試指南：javaguide.cn";
// 創建MD5摘要對象
MessageDigest messageDigest = MessageDigest.getInstance("MD5");
messageDigest.update(originalString.getBytes(StandardCharsets.UTF_8));
// 計算哈希值
byte[] result = messageDigest.digest();
// 將哈希值轉換爲十六進制字符串
String hexString = new HexBinaryAdapter().marshal(result);
System.out.println("Original String: " + originalString);
System.out.println("MD5 Hash: " + hexString.toLowerCase());
```

輸出：

```bash
Original String: Java學習 + 面試指南：javaguide.cn
MD5 Hash: fb246796f5b1b60d4d0268c817c608fa
```

### SHA

SHA（Secure Hash Algorithm）系列算法是一組密碼哈希算法，用於將任意長度的數據映射爲固定長度的哈希值。SHA 系列算法由美國國家安全局（NSA）於 1993 年設計，目前共有 SHA-1、SHA-2、SHA-3 三種版本。

SHA-1 算法將任意長度的數據映射爲 160 位的哈希值。然而，SHA-1 算法存在一些嚴重的缺陷，比如安全性低，容易受到碰撞攻擊和長度擴展攻擊。因此，SHA-1 算法已經不再被推薦使用。 SHA-2 家族（如 SHA-256、SHA-384、SHA-512 等）和 SHA-3 系列是 SHA-1 算法的替代方案，它們都提供了更高的安全性和更長的哈希值長度。

SHA-2 家族是在 SHA-1 算法的基礎上改進而來的，它們採用了更復雜的運算過程和更多的輪次，使得攻擊者更難以通過預計算或巧合找到碰撞。

爲了尋找一種更安全和更先進的密碼哈希算法，美國國家標準與技術研究院（National Institute of Standards and Technology，簡稱 NIST）在 2007 年公開徵集 SHA-3 的候選算法。NIST 一共收到了 64 個算法方案，經過多輪的評估和篩選，最終在 2012 年宣佈 Keccak 算法勝出，成爲 SHA-3 的標準算法（SHA-3 與 SHA-2 算法沒有直接的關係）。 Keccak 算法具有與 MD 和 SHA-1/2 完全不同的設計思路，即海綿結構（Sponge Construction），使得傳統攻擊方法無法直接應用於 SHA-3 的攻擊中（能夠抵抗目前已知的所有攻擊方式包括碰撞攻擊、長度擴展攻擊、差分攻擊等）。

由於 SHA-2 算法還沒有出現重大的安全漏洞，而且在軟件中的效率更高，所以大多數人還是傾向於使用 SHA-2 算法。

相比 MD5 算法，SHA-2 算法之所以更強，主要有兩個原因：

- 哈希值長度更長：例如 SHA-256 算法的哈希值長度爲 256 位，而 MD5 算法的哈希值長度爲 128 位，這就提高了攻擊者暴力破解或者彩虹表攻擊的難度。
- 更強的碰撞抗性：SHA 算法採用了更復雜的運算過程和更多的輪次，使得攻擊者更難以通過預計算或巧合找到碰撞。目前還沒有找到任何兩個不同的數據，它們的 SHA-256 哈希值相同。

當然，SHA-2 也不是絕對安全的，也有被暴力破解或者彩虹表攻擊的風險，所以，在實際的應用中，加鹽還是必不可少的。

Java 提供了對 SHA 算法系列的支持，包括 SHA-1、SHA-256、SHA-384 和 SHA-512。

SHA-256 代碼示例（未加鹽）：

```java
String originalString = "Java學習 + 面試指南：javaguide.cn";
// 創建SHA-256摘要對象
MessageDigest messageDigest = MessageDigest.getInstance("SHA-256");
messageDigest.update(originalString.getBytes());
// 計算哈希值
byte[] result = messageDigest.digest();
// 將哈希值轉換爲十六進制字符串
String hexString = new HexBinaryAdapter().marshal(result);
System.out.println("Original String: " + originalString);
System.out.println("SHA-256 Hash: " + hexString.toLowerCase());
```

輸出：

```bash
Original String: Java學習 + 面試指南：javaguide.cn
SHA-256 Hash: 184eb7e1d7fb002444098c9bde3403c6f6722c93ecfac242c0e35cd9ed3b41cd
```

### Bcrypt

Bcrypt 算法是一種基於 Blowfish 加密算法的密碼哈希算法，專門爲密碼加密而設計，安全性高。

由於 Bcrypt 採用了 salt（鹽） 和 cost（成本） 兩種機制，它可以有效地防止彩虹表攻擊和暴力破解攻擊，從而保證密碼的安全性。salt 是一個隨機生成的字符串，用於和密碼混合，增加密碼的複雜度和唯一性。cost 是一個數值參數，用於控制 Bcrypt 算法的迭代次數，增加密碼哈希的計算時間和資源消耗。

Bcrypt 算法可以根據實際情況進行調整加密的複雜度，可以設置不同的 cost 值和 salt 值，從而滿足不同的安全需求，靈活性很高。

Java 應用程序的安全框架 Spring Security 支持多種密碼編碼器，其中 `BCryptPasswordEncoder` 是官方推薦的一種，它使用 BCrypt 算法對用戶的密碼進行加密存儲。

```java
@Bean
public PasswordEncoder passwordEncoder(){
    return new BCryptPasswordEncoder();
}
```

## 對稱加密

對稱加密算法是指加密和解密使用同一個密鑰的算法，也叫共享密鑰加密算法。

![對稱加密](https://oss.javaguide.cn/github/javaguide/system-design/security/encryption-algorithms/symmetric-encryption.png)

常見的對稱加密算法有 DES、3DES、AES 等。

### DES 和 3DES

DES（Data Encryption Standard）使用 64 位的密鑰(有效祕鑰長度爲 56 位,8 位奇偶校驗位)和 64 位的明文進行加密。

雖然 DES 一次只能加密 64 位，但我們只需要把明文劃分成 64 位一組的塊，就可以實現任意長度明文的加密。如果明文長度不是 64 位的倍數，必須進行填充，常用的模式有 PKCS5Padding, PKCS7Padding, NOPADDING。

DES 加密算法的基本思想是將 64 位的明文分成兩半，然後對每一半進行多輪的變換，最後再合併成 64 位的密文。這些變換包括置換、異或、選擇、移位等操作，每一輪都使用了一個子密鑰，而這些子密鑰都是由同一個 56 位的主密鑰生成的。DES 加密算法總共進行了 16 輪變換，最後再進行一次逆置換，得到最終的密文。

![DES（Data Encryption Standard）](https://oss.javaguide.cn/github/javaguide/system-design/security/des-steps.jpg)

這是一個經典的對稱加密算法，但也有明顯的缺陷，即 56 位的密鑰安全性不足，已被證實可以在短時間內破解。

爲了提高 DES 算法的安全性，人們提出了一些變種或者替代方案，例如 3DES（Triple DES）。

3DES（Triple DES）是 DES 向 AES 過渡的加密算法，它使用 2 個或者 3 個 56 位的密鑰對數據進行三次加密。3DES 相當於是對每個數據塊應用三次 DES 的對稱加密算法。

爲了兼容普通的 DES，3DES 並沒有直接使用 加密->加密->加密 的方式，而是採用了加密->解密->加密 的方式。當三種密鑰均相同時，前兩步相互抵消，相當於僅實現了一次加密，因此可實現對普通 DES 加密算法的兼容。3DES 比 DES 更爲安全，但其處理速度不高。

### AES

AES（Advanced Encryption Standard）算法是一種更先進的對稱密鑰加密算法，它使用 128 位、192 位或 256 位的密鑰對數據進行加密或解密，密鑰越長，安全性越高。

AES 也是一種分組(或者叫塊)密碼，分組長度只能是 128 位，也就是說，每個分組爲 16 個字節。AES 加密算法有多種工作模式（mode of operation），如：ECB、CBC、OFB、CFB、CTR、XTS、OCB、GCM（目前使用最廣泛的模式）。不同的模式參數和加密流程不同，但是核心仍然是 AES 算法。

和 DES 類似，對於不是 128 位倍數的明文需要進行填充，常用的填充模式有 PKCS5Padding, PKCS7Padding, NOPADDING。不過，AES-GCM 是流加密算法，可以對任意長度的明文進行加密，所以對應的填充模式爲 NoPadding，即無需填充。

AES 的速度比 3DES 快，而且更安全。

![AES（Advanced Encryption Standard）](https://oss.javaguide.cn/github/javaguide/system-design/security/aes-steps.jpg)

DES 算法和 AES 算法簡單對比（圖片來自於：[RSA vs. AES Encryption: Key Differences Explained](https://cheapsslweb.com/blog/rsa-vs-aes-encryption)）：

![DES 和 AES 對比](https://oss.javaguide.cn/github/javaguide/system-design/security/des-vs-aes.png)

基於 Java 實現 AES 算法代碼示例：

```java
private static final String AES_ALGORITHM = "AES";
// AES密鑰
private static final String AES_SECRET_KEY = "4128D9CDAC7E2F82951CBAF7FDFE675B";
// AES加密模式爲GCM，填充方式爲NoPadding
// AES-GCM 是流加密（Stream cipher）算法，所以對應的填充模式爲 NoPadding，即無需填充。
private static final String AES_TRANSFORMATION = "AES/GCM/NoPadding";
// 加密器
private static Cipher encryptionCipher;
// 解密器
private static Cipher decryptionCipher;

/**
 * 完成一些初始化工作
 */
public static void init() throws Exception {
    // 將AES密鑰轉換爲SecretKeySpec對象
    SecretKeySpec secretKeySpec = new SecretKeySpec(AES_SECRET_KEY.getBytes(), AES_ALGORITHM);
    // 使用指定的AES加密模式和填充方式獲取對應的加密器並初始化
    encryptionCipher = Cipher.getInstance(AES_TRANSFORMATION);
    encryptionCipher.init(Cipher.ENCRYPT_MODE, secretKeySpec);
    // 使用指定的AES加密模式和填充方式獲取對應的解密器並初始化
    decryptionCipher = Cipher.getInstance(AES_TRANSFORMATION);
    decryptionCipher.init(Cipher.DECRYPT_MODE, secretKeySpec, new GCMParameterSpec(128, encryptionCipher.getIV()));
}

/**
 * 加密
 */
public static String encrypt(String data) throws Exception {
    byte[] dataInBytes = data.getBytes();
    // 加密數據
    byte[] encryptedBytes = encryptionCipher.doFinal(dataInBytes);
    return Base64.getEncoder().encodeToString(encryptedBytes);
}

/**
 * 解密
 */
public static String decrypt(String encryptedData) throws Exception {
    byte[] dataInBytes = Base64.getDecoder().decode(encryptedData);
    // 解密數據
    byte[] decryptedBytes = decryptionCipher.doFinal(dataInBytes);
    return new String(decryptedBytes, StandardCharsets.UTF_8);
}

public static void main(String[] args) throws Exception {
    String originalString = "Java學習 + 面試指南：javaguide.cn";
    init();
    String encryptedData = encrypt(originalString);
    String decryptedData = decrypt(encryptedData);
    System.out.println("Original String: " + originalString);
    System.out.println("AES Encrypted Data : " + encryptedData);
    System.out.println("AES Decrypted Data : " + decryptedData);
}
```

輸出：

```bash
Original String: Java學習 + 面試指南：javaguide.cn
AES Encrypted Data : E1qTkK91suBqToag7WCyoFP9uK5hR1nSfM6p+oBlYj71bFiIVnk5TsQRT+zpjv8stha7oyKi3jQ=
AES Decrypted Data : Java學習 + 面試指南：javaguide.cn
```

## 非對稱加密

非對稱加密算法是指加密和解密使用不同的密鑰的算法，也叫公開密鑰加密算法。這兩個密鑰互不相同，一個稱爲公鑰，另一個稱爲私鑰。公鑰可以公開給任何人使用，私鑰則要保密。

如果用公鑰加密數據，只能用對應的私鑰解密（加密）；如果用私鑰加密數據，只能用對應的公鑰解密（簽名）。這樣就可以實現數據的安全傳輸和身份認證。

![非對稱加密](https://oss.javaguide.cn/github/javaguide/system-design/security/encryption-algorithms/asymmetric-encryption.png)

常見的非對稱加密算法有 RSA、DSA、ECC 等。

### RSA

RSA（Rivest–Shamir–Adleman algorithm）算法是一種基於大數分解的困難性的非對稱加密算法，它需要選擇兩個大素數作爲私鑰的一部分，然後計算出它們的乘積作爲公鑰的一部分（尋求兩個大素數比較簡單，而將它們的乘積進行因式分解卻極其困難）。RSA 算法原理的詳細介紹，可以參考這篇文章：[你真的瞭解 RSA 加密算法嗎？ - 小傅哥](https://www.cnblogs.com/xiaofuge/p/16954187.html)。

RSA 算法的安全性依賴於大數分解的難度，目前已經有 512 位和 768 位的 RSA 公鑰被成功分解，因此建議使用 2048 位或以上的密鑰長度。

RSA 算法的優點是簡單易用，可以用於數據加密和數字簽名；缺點是運算速度慢，不適合大量數據的加密。

RSA 算法是是目前應用最廣泛的非對稱加密算法，像 SSL/TLS、SSH 等協議中就用到了 RSA 算法。

![HTTPS 證書籤名算法中帶RSA 加密的SHA-256 ](https://oss.javaguide.cn/github/javaguide/system-design/security/encryption-algorithms/https-rsa-sha-256.png)

基於 Java 實現 RSA 算法代碼示例：

```java
private static final String RSA_ALGORITHM = "RSA";

/**
 * 生成RSA密鑰對
 */
public static KeyPair generateKeyPair() throws NoSuchAlgorithmException {
    KeyPairGenerator keyPairGenerator = KeyPairGenerator.getInstance(RSA_ALGORITHM);
    // 密鑰大小爲2048位
    keyPairGenerator.initialize(2048);
    return keyPairGenerator.generateKeyPair();
}

/**
 * 使用公鑰加密數據
 */
public static String encrypt(String data, PublicKey publicKey) throws Exception {
    Cipher cipher = Cipher.getInstance(RSA_ALGORITHM);
    cipher.init(Cipher.ENCRYPT_MODE, publicKey);
    byte[] encryptedData = cipher.doFinal(data.getBytes(StandardCharsets.UTF_8));
    return Base64.getEncoder().encodeToString(encryptedData);
}

/**
 * 使用私鑰解密數據
 */
public static String decrypt(String encryptedData, PrivateKey privateKey) throws Exception {
    byte[] decodedData = Base64.getDecoder().decode(encryptedData);
    Cipher cipher = Cipher.getInstance(RSA_ALGORITHM);
    cipher.init(Cipher.DECRYPT_MODE, privateKey);
    byte[] decryptedData = cipher.doFinal(decodedData);
    return new String(decryptedData, StandardCharsets.UTF_8);
}

public static void main(String[] args) throws Exception {
    KeyPair keyPair = generateKeyPair();
    PublicKey publicKey = keyPair.getPublic();
    PrivateKey privateKey = keyPair.getPrivate();
    String originalString = "Java學習 + 面試指南：javaguide.cn";
    String encryptedData = encrypt(originalString, publicKey);
    String decryptedData = decrypt(encryptedData, privateKey);
    System.out.println("Original String: " + originalString);
    System.out.println("RSA Encrypted Data : " + encryptedData);
    System.out.println("RSA Decrypted Data : " + decryptedData);
}
```

輸出：

```bash
Original String: Java學習 + 面試指南：javaguide.cn
RSA Encrypted Data : T9ey/CEPUAhZm4UJjuVNIg8RPd1fQ32S9w6+rvOKxmuMumkJY2daFfWuCn8A73Mk5bL6TigOJI0GHfKOt/W2x968qLM3pBGCcPX17n4pR43f32IIIz9iPdgF/INOqDxP5ZAtCDvTiuzcSgDHXqiBSK5TDjtj7xoGjfudYAXICa8pWitnqDgJYoo2J0F8mKzxoi8D8eLE455MEx8ZT1s7FUD/z7/H8CfShLRbO9zq/zFI06TXn123ufg+F4lDaq/5jaIxGVEUB/NFeX4N6OZCFHtAV32mw71BYUadzI9TgvkkUr1rSKmQ0icNhnRdKedJokGUh8g9QQ768KERu92Ibg==
RSA Decrypted Data : Java學習 + 面試指南：javaguide.cn
```

### DSA

DSA（Digital Signature Algorithm）算法是一種基於離散對數的困難性的非對稱加密算法，它需要選擇一個素數 q 和一個 q 的倍數 p 作爲私鑰的一部分，然後計算出一個模 p 的原根 g 和一個模 q 的整數 y 作爲公鑰的一部分。DSA 算法的安全性依賴於離散對數的難度，目前已經有 1024 位的 DSA 公鑰被成功破解，因此建議使用 2048 位或以上的密鑰長度。

DSA 算法的優點是數字簽名速度快，適合生成數字證書；缺點是不能用於數據加密，且簽名過程需要隨機數。

DSA 算法簽名過程：

1. 使用消息摘要算法對要發送的數據進行加密，生成一個信息摘要，也就是一個短的、唯一的、不可逆的數據表示。
2. 發送方用自己的 DSA 私鑰對信息摘要再進行加密，形成一個數字簽名，也就是一個可以證明數據來源和完整性的數據附加。
3. 將原始數據和數字簽名一起通過互聯網傳送給接收方。
4. 接收方用發送方的公鑰對數字簽名進行解密，得到信息摘要。同時，接收方也用消息摘要算法對收到的原始數據進行加密，得到另一個信息摘要。接收方將兩個信息摘要進行比較，如果兩者一致，則說明在傳送過程中數據沒有被篡改或損壞；否則，則說明數據已經失去了安全性和保密性。

![DSA 算法簽名過程](https://oss.javaguide.cn/github/javaguide/system-design/security/encryption-algorithms/dsa-algorithm-signing-process.png)

## 總結

這篇文章介紹了三種加密算法：哈希算法、對稱加密算法和非對稱加密算法。

- 哈希算法是一種用數學方法對數據生成一個固定長度的唯一標識的技術，可以用來驗證數據的完整性和一致性，常見的哈希算法有 MD、SHA、MAC 等。
- 對稱加密算法是一種加密和解密使用同一個密鑰的算法，可以用來保護數據的安全性和保密性，常見的對稱加密算法有 DES、3DES、AES 等。
- 非對稱加密算法是一種加密和解密使用不同的密鑰的算法，可以用來實現數據的安全傳輸和身份認證，常見的非對稱加密算法有 RSA、DSA、ECC 等。

## 參考

- 深入理解完美哈希 - 騰訊技術工程：<https://mp.weixin.qq.com/s/M8Wcj8sZ7UF1CMr887Puog>
- 寫給開發人員的實用密碼學（二）—— 哈希函數：<https://thiscute.world/posts/practical-cryptography-basics-2-hash/>
- 奇妙的安全旅行之 DSA 算法：<https://zhuanlan.zhihu.com/p/347025157>
- AES-GCM 加密簡介：<https://juejin.cn/post/6844904122676690951>
- Java AES 256 GCM Encryption and Decryption Example | JCE Unlimited Strength：<https://www.javainterviewpoint.com/java-aes-256-gcm-encryption-and-decryption/>

<!-- @include: @article-footer.snippet.md -->
