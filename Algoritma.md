# Binary Search
Misalkan kita ingin mencari suatu nilai dalam list/array tentunya banyak metode yang dapat digunakan salah satunya adalah metode binary search.

1. Apa itu Binary Search?!?!?!
* Binary search adaalah metode mencari nilai dalam list dengan cara mencari dari tengah terlebih dahulu
* Setelah dari tengah, tergantung dengan apa yang anda cari algoritma Binary Search akan menentukan mencari ke kanan (*ke angka yang lebih besar) 
atau ke kiri (*ke angka yang lebih kecil)
* Umumnya Binary Search akan mengeluarkan Output index dimana angka yang anda cari berada 
* Syarat Binary search, list harus urut terlebih dahulu dari terkecil hingga terbesar seperti: ``[0,1,2,3,4,5,15,10]``
```Pyhton
test_list=[2,9,4,1,8]
test_sort=sorted(test_list)
test_sort
```
![](https://cdn.discordapp.com/attachments/776073635982475265/1214245965532237914/710f7c70-c781-434d-80a4-d892c2c720e1.png?ex=65f869ad&is=65e5f4ad&hm=cc3b6ed77726d4530f2626457093f77e1c7beda8dffa44cb339e3330465967ff&)
## Binary Search Vs Simple Search
Simple search adalah metode dasar untuk mencari suatu angka/kata dalam suatu list, ``for i in test_list``. 

Syntax tersebut akan mengecek setiap item didalam list tersebut. Syntax tersebut bekerja sesuai dengan urutan dari list tersebut sendiri, jadi jika kita dihadapkan dengan array/list yang memiliki panjang yang banyak tentu akan tidak efektif. Perbedaan keduanya terletak di cara kerja algoritma tersebut dengan menggunakan algoritma Binary Search proses pengecekan dapat berkurang dari yang awalnya harus mengecek 1024 item berurutan menjadi hanya perlu mengecek 10 kali.
### Logaritma
Logaritma dapat digunakan untuk melihat ke-efektifan Binary Search ini dengan menggunakan rumus
```Pyhton
import math as mt
mt.log(n,2)
```
Dengan nilai n adalah panjang dari list yang akan kita search.

## Contoh cara kerja Binary Search
Misalnya kita disini mencari angka 14 di dalam list dibawah

![](https://cdn.discordapp.com/attachments/776073635982475265/1214229120842469457/Untitled.png?ex=65f859fd&is=65e5e4fd&hm=f0e243419a7f01e1530807ea89dde31d41ffd1d6dc1c9b0c535e07ae64fdea20&)
```Pyhton
def binary_search(arr, look):
    low = 0
    high = len(arr) - 1
    mid = 0
```
![](https://cdn.discordapp.com/attachments/776073635982475265/1214230218336763956/Untitleds.png?ex=65f85b03&is=65e5e603&hm=6a97a61ea10066a451d4870fca1b668f4ded4a0fae58695dc8b7edd9041f5f9e&)
```Pyhton
while low <= high:
        mid = ((high + low) // 2)
        if arr[mid] < look:
            low = mid + 1
        elif arr[mid] > look:
            high = mid - 1
        else:
            return mid
    return -1
```
* Loop akan terjadi jika variabel low lebih kecil daripada high.
* Jika tebakan tengah lebih kecil dari angka yang dicari maka nilai low akan menjadi mid+1 pada kasus ini nilai low setelah loop pertama akan menjadi 5
* Awalnya low = 0, kemudian mid = ((6+0)//2) yang bernilai 3
* Karena mengecek dari tengah program mengecek apakah nilai 14 berada di tengah kah, sebelah kanan kah, atau sebelah kiri di list [1,4,7,9,11,14,30]
* Karena nilai di index 3 adalah 9 dan 9 < 14 maka program akan masuk di percabangan if, dimana low = 3+1
* Kembali ke proses mid = ((6+4)//2) yang bernilai 5
* Program mengecek apakah index 5 adalah 14, ternyata benar maka akan masuk di percabangan else dimana akan mengembalikan nilai mid yaitu 5

***
# Running Time
Running Time dalam algoritma adalah waktu yang dibutuhkan oleh algoritma untuk menyelesaikan masalah yang telah diberikan. Salah satu contoh mudah adalah penggunaan Binary Search, dengan menggunakan Binary Search itu membantu mengurangi Running Time.

## Big O notation
Notasi Big O digunakan dalam analisis pertumbuhan dari algoritma, dan bertujuan untuk memudahkan kita dengan memberi gambaran umum seberapa cepat algoritma menyelesaikan masalah.
contoh
1. Big O linear (O(n)) yaitu kecepatan algoritma yang berkembang secara linear dengan input atau seperti simple search menggunakan metode satu-satu dalam menyelesaikan masalah 
2. Big O logarithmic (O(log n)) yaitu kecepatan algoritma yang berkembang secara logarithmic dengan input atau seperti binary search