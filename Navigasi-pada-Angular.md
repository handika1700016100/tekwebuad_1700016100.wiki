**Assalammualaikum wr wb...**

Pada pertemuan ini saya membuat navigasi pada angular diwindows:
1. Halaman baru pada Angular
2. Navigasi untuk mengarahkan ke halaman baru tersebut, dan kembali ke halaman semula.

Berikut langkah-langkahnya :

*praktikum1 & praktikum2 percobaan.

Tahap pertama kita melakukan perintah (ng g component pages/praktikum3) untuk mengawali membuat isi baru dalam pages.
![1](https://user-images.githubusercontent.com/62321356/77929309-b515eb80-72d3-11ea-9713-a6e50de58d12.png)


setelah melakukan perintah diatas tampilan berhasil seperti dibawah ini byang saya tandai. 
![2](https://user-images.githubusercontent.com/62321356/77929321-b7784580-72d3-11ea-968a-c1afd03761ef.png)

Ketika sudah selesai dan tampil isi pages baru dengan nama(praktikum3) lalu kita cek isinya apakah sesuai.
![3](https://user-images.githubusercontent.com/62321356/77929324-b810dc00-72d3-11ea-86a0-4e35a5aa5036.png)

Kemudian kita membuka (app-routing.module.ts) seperti dibawah ini.
![4DULUAN](https://user-images.githubusercontent.com/62321356/77929331-b8a97280-72d3-11ea-9bb1-7c2dd17d128e.png)

Lalu pada bagian (app-routing.module.ts)ini kita membuat path baru dengan nama path 'praktikum3' dan component: Praktikum3Component. seperti gambar dibawah ini.
![4](https://user-images.githubusercontent.com/62321356/77929328-b8a97280-72d3-11ea-8fd3-d93caf2e2f24.png)

Setelah membuat path baru kemudian kita melakukan import baru seperti gambar dibawah ini, yang sudah saya tandai.
![5](https://user-images.githubusercontent.com/62321356/77929332-b9420900-72d3-11ea-8fc3-b509a57d27e4.png)

Lalu kita membuka bagian (app.module.ts) untuk dapat melihat import dan declarations yang kita buat
![6](https://user-images.githubusercontent.com/62321356/77929334-b9da9f80-72d3-11ea-96ee-b609009dd786.png)

Kita buka pada bagian (halaman-utama.html) disini kita membuat bagian yang akan kita bikin link. contoh dibawah ini sesuai yang sudah saya tandai
![7](https://user-images.githubusercontent.com/62321356/77929338-ba733600-72d3-11ea-999b-2c618b58ca3b.png)

Pada bagian ini masih sama pada langkah sebelumnya hanya saja disini kita menambahkan <router-outlet></router-outlet> untuk mengatur tata letak bagian.
![8](https://user-images.githubusercontent.com/62321356/77929340-bb0bcc80-72d3-11ea-9fc0-64c77d8cf1dd.png)

Pada bagian ini adalah isi dari sebuah link praktikumnya yang dapat di edit.
![9](https://user-images.githubusercontent.com/62321356/77929341-bba46300-72d3-11ea-9d76-5bc59878dee5.png)

Disini saya menampilkan beberapa bagian yang sudah menjadi link beserta tampilan isinya dibagian bawah.
![10](https://user-images.githubusercontent.com/62321356/77929343-bba46300-72d3-11ea-9bd3-1b04a9a3b026.png)

Dibawah ini yang saya tandai adalah isi dari bagian link yang saya buat.
![11](https://user-images.githubusercontent.com/62321356/77929345-bc3cf980-72d3-11ea-93cf-b8e6a0ddccca.png)


Bagian ini saya membuat <a href="" routerLink="/">Back</a> ini membuat perintah/bagian link untuk kembali pada bagian awal/hoe.
![12](https://user-images.githubusercontent.com/62321356/77932379-a9c4bf00-72d7-11ea-9ff4-a93ddf5f817f.png)

Ini merupakan hasil dari langkah-langkah diatas dengan beberapa bagian yang udah menjadi link serta dapat kembali ke halaman awal dengan tombol yang ada
![13](https://user-images.githubusercontent.com/62321356/77932383-ab8e8280-72d7-11ea-8752-94563bc4630b.png)


KURANG LEBIH SEPERTI ITU YANG DAPAT SAYA SAMPAIKAN KURANG LEBIHNYA MOHON MAAF... Wassalammualaikum wr wb...
TERIMAKASIH...