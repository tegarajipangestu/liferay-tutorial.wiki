
Sebuah tema yang dikembangkan berbasis dari sebuah tema. Jika Anda ingin melakukan perubahan, perubahan tersebut dilakukan di folder _diff. Struktur folder di dalam folder _diff harus mengikuti direktori induknya. Secara garis besar : 

> Tema baru = Tema dasar + _diff

### Directory Preparation
Buatlah folder yang sama dengan folder-folder yang ada di directory parent dari _diff (css, images, js, template)
Copy file custom.css, file _aul_variables.scss  ke _diff/css, 
Copy init_custom.ftl, navigation.ftl, and portal_normal.ftl dari the docroot/templates directory ke the diffs/templates directory.
Tambahkan dua baru kode berikut di _aul_variables.scss
$bkColor: #FFF;$themeMainColor: #DF5946;
Copy lunar-resort-logo.png dari the /images directory ke_diffs/images -> membuat thumbnail
Buat folder /deploy di bundles, copy guestbook_portal.war ke directory tersebut

