
Sebuah tema yang dikembangkan berbasis dari sebuah tema. Jika Anda ingin melakukan perubahan, perubahan tersebut dilakukan di folder _diff. Struktur folder di dalam folder _diff harus mengikuti direktori induknya. Secara garis besar : 

> Tema baru = Tema dasar + _diff

### Directory Preparation
1. Buatlah folder yang sama dengan folder-folder yang ada di directory parent dari _diff (css, images, js, template)
2. Copy file ```custom.css```, file ```_aul_variables.scss```  ke ```_diff/css```, 
3. Copy ```init_custom.ftl```, ```navigation.ftl```, and ```portal_normal.ftl``` dari the ```docroot/templates``` directory ke the ```diffs/templates``` directory.
4. Tambahkan dua baru kode berikut di ```_aul_variables.scss```
```
$bkColor: #FFF; 
$themeMainColor: #DF5946;
```
5. Copy lunar-resort-logo.png dari the ```/images``` directory ke ```_diffs/images```
6. Buat folder ```/deploy``` di bundles, copy guestbook_portal.war ke directory tersebut

Struktur dari halaman tema adalah sebagai berikut : 
![](https://dev.liferay.com/documents/12052/521017/html-diagram.png/b1cb6b4d-6110-4264-8987-f00f70a89d77?version=1.0&t=1464815986890)

