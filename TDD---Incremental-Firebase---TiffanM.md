# **Technical Design Document**

![](RackMultipart20211006-4-kuu6fx_html_16f89748a8082b37.png)

### **[Incremental + Firebase]**

TiffanM – 3219018 – 415

# **Content version history**

| **Time** | **Ver** | **Author** | **Changes/improvement** |
| --- | --- | --- | --- |
| **­09/09/2021** | V0.1 | TiffanM | Initial Document |
| **03/10/2021** | V1.0 | TiffanM | Penambahan save data local dan cloud |

# **Table of Content**

### [0. Template Version history](about:blank)[1](about:blank)

### [00. Content version history](about:blank)[2](about:blank)

### [000. Table of Content](about:blank)[3](about:blank)

### [1. Introduction](about:blank)[4](about:blank)

### [2. Technical Overview](about:blank)[5](about:blank)

### [2.1.Target System Requirements](about:blank)[5](about:blank)

### [2.2. Tools Used](about:blank)[5](about:blank)

### [2.3. Engines &amp; Middleware](about:blank)[5](about:blank)

### [2.4. File Format](about:blank)[5](about:blank)

### [2.5. Technical Code](about:blank)[5](about:blank)

### [3. Technical Feature](about:blank)[6](about:blank)

### [3.1. Feature A](about:blank)[6](about:blank)

### [4. Technical Design](about:blank)[7](about:blank)

### [4.2. Class Diagram](about:blank)[7](about:blank)

### [4.3. Activity Diagram](about:blank)[8](about:blank)

### [5. Administrative Data](about:blank)[9](about:blank)

### [5.1. Server](about:blank)[9](about:blank)

### [5.2. Database](about:blank)[9](about:blank)

### [5.3. Other](about:blank)[9](about:blank)

### [6. Reusable Codes](about:blank)[10](about:blank)

### [6.1. FB Module](about:blank)[10](about:blank)

# 1. **Introduction**

Incremental game merupakan sebuah permainan bergaya _casual_ dimana player hanya perlu klik atau menyentuh layar pada area tertentu untuk menambah poin atau uang, game ini menggunakan auto-collect system agar ketika player capek menyentuh layar game ini tetap berjalan.

  ## 1. _ **Purpose &amp; Objective** _

Incremental game ditargetkan untuk para pemain casual terutama yang bingung ingin menghabiskan waktunya untuk apa, dan juga untuk mereka-mereka yang ingin bermain game di sela-sela aktifitas yang sibuk.

  ## 1. _ **Project Scope** _

Game ini diimplementasikan dengan fitur-fitur berikut :

- Tap to collect resource.
- Unlock dan Upgrade level.
- Achievement in game.
- Auto-collect resource.

# 2. **Technical Overview**
  ## 2.1. _ **Target System Requirements** _

**Platform/OS** : Windows XP/7/8/10, Android 4.1 API level 16.

**RAM** : Windows 1GB, Android 512MB.

  ## 2.2. _ **Tools Used** _

| **Users** | **Tool** | **Use** |
| --- | --- | --- |
| **Programming** | Unity | **Unity 2018.3.3** |
| **Programming** | Android SDK + OpenJDK | **1.8.0\_152** |
| **Programming** | Android NDK | **Android NDK r16b** |
| **Service** | Firebase | **8.3.0** |

  ## 2.3. _ **Engines &amp; Middleware** _

Game incremental ini akan dibuat menggunakan Unity2D engine agar memudahkan pengembangan game.

  ## 2.4. _ **File Format** _

| **File type** | **Extension** | **Description** |
| --- | --- | --- |
| **Assets** | .png | Gambar yang dipakai dalam game |
| **Script** | .cs | Script game |

  ## 2.5. _ **Technical Code** _
    ### 2.5.1. Technical specification

| **Type** | **Description** |
| --- | --- |
| **Platform** | Pc Windows, Android Mobile |
| **Programming language** | C# |

# 3. **Technical Feature**
  ## 3.1. _ **Fitur A** _

Game incremental memiliki objek-objek seperti contohnya Coin yang ketika di-tap akan menghasilkan poin/uang dalam game.

    ### 3.1.1. **Solution 1**

Tap collect ditambahkan agar player dapat tap untuk menghasilkan poin/uang.

    ### 3.1.2. **Solution 2**

Tap area ditambahkan agar player dapat memainkannya hanya dengan tap pada area tertentu.

    ### 3.1.3. **Selected Implementation**

Auto-collect system diterapkan agar player bisa tetap mengumpulkan resource secara otimatis tanpa perlu tap terus.

# 4 . **Technical Design**
  ## 4.1. _ **Class Diagram** _
![](https://firebasestorage.googleapis.com/v0/b/incremental-firebase-2c21f.appspot.com/o/classdiagramtiffan.png?alt=media&token=6e3316dd-ea70-473f-bb8f-a84ac813e376)
  ## 4.2. _ **Activity Diagram** _
![](https://firebasestorage.googleapis.com/v0/b/incremental-firebase-2c21f.appspot.com/o/Screenshot%20(197).png?alt=media&token=6cc23d41-dbfc-4df2-82ec-d7f2d53bdfa5)

# 5. **Administrative Data**
  ## 5.1. _ **Other** _

| Item | Value | Note |
| --- | --- | --- |
| Google firebase account | [Tiffanmaulana07@gmail.com](mailto:Tiffanmaulana07@gmail.com) | Akun gmail |
| Username | Firebase123 (boongan) | Username firebase |
| Password | Firebase123 (boongan) | Password firebase |

# 6. **Reusable Codes**

- AchievementController.cs : Digunakan untuk mengatur achievement, menampilkan pop up notifikasi achievement, dan mengatur tipe-tipe achievement.
- ResourceController.cs : Digunakan untuk mengatur resource config, resource parent, resource prefab, tap text prefab, gold idon, gold info, dan auto collect info.
- TapText.cs : Digunakan untuk menampilkan teks ketika player meng-klik coin.
- GameManager.cs : Digunakan untuk mengatur resource button, image, deskripsi, upgrade cost, dan unlock cost.
- AnalysisManager.cs : Digunakan untuk menganalisis game dan para player yang sedang online.

  ## 6.1. _ **Modul A** _
    ### 6.1.1. **Description**

Modul ini digunakan untuk mengimplementasikan Incremental game tugas programming ch9 Agate x Kampus Merdeka