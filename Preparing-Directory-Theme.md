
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

Pada bagian ini, anda akan melakukan perubahan pada portal_normal.ftl dan navigation.ftl untuk menyesuaikan dengan tutorial-tutorial selanjutnya
1.	Buka portal_normal.ftl dan temukan ```<body class="${css_class}">```. Ubahlah kode tersebut menjadi kode dibawah ini : 
```
<body class="${css_class} dockbar-split">
```
Kode tersebut akan membuat tema menggunakan dockbar yang tersedia pada tema Liferay Classic
2.	Hapuslah kode dibawah ini pada file ```portal_normal.ftl```
```
<#if !is_signed_in>
    <a href="${sign_in_url}" data-redirect="${is_login_redirect_
    required?string}" id="sign-in" rel="nofollow">${sign_in_text}</a>
</#if>
```
3.	Temukan ```<@liferay.dockbar />``` dan hapus ```<#if is_signed_in>``` dan tag penutupnya ```</#if>```. Hal ini akan membuat dockbar akan muncul ketika user telah login ataupun tidak login
4.	Masukkan kode dibawah ini sebelum tag ```</div>``` terakhir 
```
<#if the_title != "Reservation">
    <div id="reserveBtnWrapper">
        <span id="reserveBtn">
        <a href="/web/guest/reservation">Make Your Reservation!</a>
        </span>
    </div>
</#if>
```
Kode ini akan membuat button reservasi di setiap halaman, kecuali halaman tersebut adalah halaman reservasi
5. Simpan file ```portal_normal.ftl```

Untuk file navigation.ftl akan dilakukan perubahan. Buka file tersebut dan ubah keseluruhan konten menjadi kode dibawah ini : 
```
<nav class="${nav_css_class}" id="navigation" role="navigation">
    <ul aria-label="<@liferay.language key="site-pages" />" 
    role="menubar">
        <#list nav_items as nav_item>
            <#assign nav_item_attr_has_popup = "" />
            <#assign nav_item_attr_selected = "" />
            <#assign nav_item_css_class = "lfr-nav-item" />
            <#assign nav_item_caret = "" />
            <#assign nav_item_link_css_class = "" />

            <#if nav_item.isSelected()>
                <#assign nav_item_attr_selected = "aria-selected='true'" 
                />
                <#assign nav_item_css_class = "${nav_item_css_class} 
                selected active" />
            </#if>
            <#if nav_item.hasChildren()>
                <#assign nav_item_attr_has_popup = 
                "aria-haspopup='true'" />
                <#assign nav_item_caret = "<b class='icon-caret-down'>
                </b>" />
                <#assign nav_item_css_class = "${nav_item_css_class} 
                dropdown" />
                <#assign nav_item_link_css_class = "dropdown-toggle" />
            </#if>

            <li ${nav_item_attr_selected} class="${nav_item_css_class}" 
            id="layout_${nav_item.getLayoutId()}" role="presentation">
                <a aria-labelledby="layout_${nav_item.getLayoutId()}" 
                ${nav_item_attr_has_popup} 
                class="${nav_item_link_css_class}" 
                href="${nav_item.getURL()}" ${nav_item.getTarget()} 
                role="menuitem"><span>${nav_item.icon()} 
                ${nav_item.getName()} ${nav_item_caret}</span></a>

                <#if nav_item.hasChildren()>
                    <ul class="dropdown-menu child-menu" role="menu">
                        <#list nav_item.getChildren() as nav_child>
                            <#assign nav_child_attr_selected = "" />
                            <#assign nav_child_css_class = 
                            "lfr-nav-item" />

                                <#if nav_item.isSelected()>
                                    <#assign nav_child_attr_selected 
                                    = "aria-selected='true'" />
                                    <#assign nav_child_css_class = 
                                    "selected" />
                                </#if>

                                <li class="${nav_child_css_class}" 
                                id="layout_${nav_child.getLayoutId()}" 
                                ${nav_child_attr_selected} 
                                role="presentation">
                                    <a aria-labelledby=
                                    "layout_${nav_child.getLayoutId()}" 
                                    href="${nav_child.getURL()}" 
                                    ${nav_child.getTarget()} 
                                    role="menuitem">
                                    ${nav_child.getName()}</a>
                                </li>
                        </#list>
                    </ul>
                </#if>
            </li>
        </#list>
    </ul>
</nav>
```

Sekarang saatnya deploy!

1. Jalankan server Tomcat. Terdapat dua acara untuk melakukan instalasi ke server
a. Untuk Liferay IDE, anda dapat mendrag folder lunar-resort-theme pada window Package Explorer, dan drop ke server yang telah berjalan. Jika proses berhasil, maka log pada console akan memunculkan keterangan bahwa deploy tema berhasil. 
b. Jika cara sebelumnya tidak berhasil, anda dapat mengakses direktori lunar-resort-theme pada <liferay-sdk>/themes dengan terminal/command prompt dan ketik ant deploy (dengan mode sudo pada linux atau mode administrator pada windows). Jika proses tersebut berhasil maka akan muncul log pada console di Liferay IDE anda
2. Buka portal dan pilih menu Admin -> Site Administration -> Pages. Pastikan bahwa yang dipilih adalah Public Pages
3. Pilih Lunar Resort Theme dan klik tombol save
4. JIka logo tema belum muncul, klik logo di sisi kanan layar, klik browse, dan pilih lunar-resort-logo.png. Kemudian klik tombol save
5. Berpindahlah ke halaman utama dan tema telah berhasil dideploy
