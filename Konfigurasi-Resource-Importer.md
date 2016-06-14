Untuk melakukan konfigurasi pada file sitemap.json, tahap-tahap yang dapat anda lakukan adalah sebagai berikut : 
1. Hapus folder ```resource-importer``` yang sudah ada di docroot/WEB-INF/src dan copy folder ```resource-importer``` dari file modul training yang didownload di awal ke direktori tersebut
2. Untuk melakukan reference ke image tersebut, cukup dengan memasukkan ```src= "[$FILE=filename.filetype$]"```

### Pengenalan sitemap.json
Untuk anda yang pernah mengembangkan web pada framework tertentu, sitemap.json ini analog dengan file routes yang melakukan pemetaan terhadap request. Namun pada file ini, anda juga dapat menentukan konten apa yang akan muncul di halaman tersebut dan organisasi kolom yang digunakan (1 kolom, 2 kolom, 3 kolom, dst). 

Contoh sitemap.json adalah sebagai berikut : 

```json
{
        "layoutTemplateId": "1_column",
        "layouts": [
                {
                        "name": "Welcome",
                        "title": "Welcome",
                        "friendlyURL": "/home",
                        "columns": [
                                [
                                        "carousel.xml",
                                        "Welcome to the Lunar Resort.html",
                                        "Amenities.html",
                                        "2 column description.html"
                                ]
                        ]
                },
                {
                        "name": "About Us",
                        "title": "About Us",
                        "friendlyURL": "/about-us",
                        "columns": [
                                [
                                        "About Us Info.html"
                                ]
                        ]
                }
```