# Technical Design Document
IncrementalGame

# Content version history

| Time          | Version | Author | Changers |
| ------------- | ------------- |--------- | -------- |
| 06-10-2021  | 0.0  | Rizqi Fakhri | Initial Document |
| 06-10-2021  | 0.1  | Rizqi Fakhri | Pengisian Document |

# Table of Content
- [Technical Design Document](#technical-design-document)
- [Content version history](#content-version-history)
- [Table of Content](#table-of-content)
- [1. Introduction](#1-introduction)
  * [1.1 Purpose & Objective](#11-purpose---objective)
  * [1.2 Project Scope](#12-project-scope)
- [2. Technical Overview](#2-technical-overview)
  * [2.1 Target System Requirements](#21-target-system-requirements)
  * [2.2 Tools Used](#22-tools-used)
  * [2.3 Engines & Middleware](#23-engines---middleware)
  * [2.4 File Format](#24-file-format)
  * [2.5 Technical Code](#25-technical-code)
- [3. Technical Feature](#3-technical-feature)
  * [3.1 Tap to Collect Gold](#31-tap-to-collect-gold)
    + [3.1.1  Implementation 1 – Tap Area](#311--implementation-1---tap-area)
    + [3.1.2 Selected Implementation](#312-selected-implementation)
  * [3.2 Auto Collect Gold](#32-auto-collect-gold)
    + [3.2.1 Implementation 1 – Game Manager](#321-implementation-1---game-manager)
    + [3.2.2 Selected Implementation](#322-selected-implementation)
  * [3.3 Unlock Resource](#33-unlock-resource)
    + [3.3.1 Implementation 1 – Active/Deadactive Game Object](#331-implementation-1---active-deadactive-game-object)
    + [3.3.2 Selected Implementation](#332-selected-implementation)
  * [3.4 Save Data Local](#34-save-data-local)
    + [3.4.1 Implementation 1 – playerPrefs](#341-implementation-1---playerprefs)
    + [3.4.2 Selected Implementation](#342-selected-implementation)
  * [3.5 Save Data Cloud](#35-save-data-cloud)
    + [3.5.1 Implementation 1 – FireBase](#351-implementation-1---firebase)
    + [3.5.2 Selected Implementation](#352-selected-implementation)
- [4. Technical Design](#4-technical-design)
  * [4.1 Class Diagram](#41-class-diagram)
  * [4.2 Activity Diagram](#42-activity-diagram)
- [5 Administrative Data](#5-administrative-data)
- [6. Reusable Codes](#6-reusable-codes)
- [7. Other Notes](#7-other-notes)

# 1. Introduction
Incremental Game merupakan game clicker dimana gameplay mekanik dari game ini adalah pemain akan mengetuk objek koin di dalam game secara berulang secara terus menerus untuk mendapatkan koin yang dapat diupgrade untuk menggandakan banyaknya koin ketika di klik, game ini juga dapat berjalan sendiri secara idle untuk mendapatkan koin akan tetapi rate incomenya ditentukan oleh level pemain.

## 1.1 Purpose & Objective
Incremental Game ditargetkan untuk pemain casual agar dapat dimainkan di sela-sela aktivitas pemain. Target utama dalam game ini adalah untuk mengumpulkan koin sebanyak-banyaknya baik dengan memainkannya secara diklik ataupun dengan income otomatis (Auto Collect Gold)

## 1.2 Project Scope
* Klik/tap untuk menambah gold (Tap to collect gold) 
* Menambah gold secara otomatis sesuai modifiernya (Auto Collect Gold) 
* Membuka dan meng upgrade kemampuan pemain (Unlock Resource) 
* Membuat penyimpanan cloud dan local
<br><br>

# 2. Technical Overview

## 2.1 Target System Requirements
**Platform/OS :** Mobile/Android <br>
**RAM :** 512MB

## 2.2 Tools Used
|User|Tool|Use|
|----|----|---|
|prog|Unity| 2018.3.3f1|
|prog|Java SDK| JDK & JRE 8|
|prog|Firebase|-|

## 2.3 Engines & Middleware
Game ini akan dibuat dengan menggunakan Unity 2D game engine dan Firebase sebagai media penyimpanan Cloud Database

## 2.4 File Format
|File Asset|Exxtension|Description|
|----------|----------|-----------|
|Asset|`.png`|Asset gambar untuk game|
|Code Script|`.cs`|Code C# untuk script game|

## 2.5 Technical Code
|Type|Description|
|----|-----------|
|Platform :| Android Mobile |
|Programing Language :|C#|

# 3. Technical Feature

## 3.1 Tap to Collect Gold
Player dapat men-tap gambar koin pada layar untuk mendapatkan gold. Banyaknya gold yang didapat setiap tap adalah total output gold setiap resource yang sudah ter-unlock.

> ### 3.1.1  Implementation 1 – Tap Area
> Membuat game object Tap Area yang mencakup semua area yang dapat di tap atau di klik oleh player untuk mendapatkan gold.

> ### 3.1.2 Selected Implementation
> Dengan mengimplementasikan “Tap Area” pada implementasi 1 pemain dapat melakukan tab atau klik dimana saja pada section tap area yang telah disediakan


## 3.2 Auto Collect Gold
Player akan mendapatkan gold secara otomatis  ketika game dibuka tanpa perlu player melakukan klik atau tap pada section tap area koin  setiap saat. Jumlah gold yang didapatkan per detik adalah 10% dari output gold normal (dengan tap koin) tergantung kepada active cost yang terpilih

> ### 3.2.1 Implementation 1 – Game Manager
> Membuat game manager untuk memanajemen banyaknya frekuensi koin yang didapatkan setiap detik. Adapun di dalam game manager berisikan source code rumusan hitungan jumlah gold yang didapatkan sesuai dengan resource yang terpilih

> ### 3.2.2 Selected Implementation
> Adapun Implementasi yang dijalankan adalah implementasi 1 menggunakan game manager

## 3.3 Unlock Resource
Ketika koin yang player miliki sudah mencukupi atau lebih besar dari pada harga yang tertera pada unlock resource, maka player dapat membuka atau membeli resource tersebut

> ### 3.3.1 Implementation 1 – Active/Deadactive Game Object
> Setiap resource “Unlock Cost” merupakan game object sehingga ketika game object tersebut active maka resource yang mewakili game object resource unlock cost tersebut akan terunlock dan akan dipakai aktif untuk mekanisme penambahan koin

> ### 3.3.2 Selected Implementation
> Active/Deactive Gameobject pada Implementation 1 akan diImplementasikan untuk mekanik unlock resource karena implementasi mudah dalam pengerjaannya

## 3.4 Save Data Local

> ### 3.4.1 Implementation 1 – playerPrefs
> Adapun untuk “Load data” menggunakan perintah PlayerPrefs. Dimana data yang akan di load dalam bentuk JSON, maka kita perlu konversi ke class User Progress Data. Jika tidak didapatkan key datanya, maka perlu dan otomatis akan dibuatkan key baru dan load permainan baru.

> ### 3.4.2 Selected Implementation
> Selected Implementation 1 yaitu playerPrefs karena lebih cepat pengerjaannya dan sudah didukung oleh Unity.

## 3.5 Save Data Cloud

> ### 3.5.1 Implementation 1 – FireBase
> Menggunakan Firebase untuk penyimpanan cloud statistik dan juga progres pemain. Melakukan pendaftaran dan setting cloud storage-nya terlebih dahulu. Kemudian proses data dalam bentuk JSON. Lalu konversi data JSON tersebut ke class User Progress Data. Jika berhasil mendapatkan file JSON, maka load scene permainannya. Jika tidak berhasil mendapatkan file JSON, maka load game dari local storage dan kemudian akan diunggah progresnya ke penyimpanan cloud.

> ### 3.5.2 Selected Implementation
> Selected Implementation 1 yaitu menggunakan Firebase sebagai cloud storage data pemain dan analitik


# 4. Technical Design

## 4.1 Class Diagram
![](https://github.com/rizqifakhri1/-IncrementalGame-Firebase/blob/main/wiki_image/Incremental_UML_Class%20(2).drawio.png)

## 4.2 Activity Diagram
![](https://github.com/rizqifakhri1/-IncrementalGame-Firebase/blob/main/wiki_image/Activity%20Diagram%20Rev3.png)

# 5 Administrative Data
Akun Firebase : rizqifakhri@gmail.com

# 6. Reusable Codes
**Tidak Ada**

# 7. Other Notes
Adapun Dokumentasi Wiki ini digunakan untuk keperluan menyimpan progres dan dokumentasi teknologi yang digunakan untuk game Incremental Game