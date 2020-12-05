# tested
Chrome, IE, Opera, Firefox, Edge, most of modern browser<br>
viewsource clean.<br>
> *Untuk mengelabui refresh bug milik firefox, gunakan vsp_kill() di awal kode dibawah require dan di akhir kode.*<br>
> *abaikan PHP warning tentang session*<br><br>

# importing viewsource_clean

```
<?php
require "/path/to/your/folder/viewsource_clean.php;
/*code goes here*/
```

# fitur (naked) v2.0.2 UP
```
vsp_inspect(true/false);
```
> jika <b>true</b> maka F12 dan klik kanan akan ter-disable.<br>
```
vsp_start($param,false/$dir,false/$loader);
```
> <b>$param</b> = contoh domain.com/?PARAM misal diisi <i>about</i><br>
<b>false/$dir</b> = jika <i>false</i> maka kode yang berada dibawah <u>vsp_start</u> akan berjalan<br>
jika mengisi <b>&dir</b> maka path yang ditentukan tersbut yang akan muncul.<br>
<b>false/$loader</b> = jika <i>false</i> maka view loader kalian tidak akan berjalan<br>
jika mengisi <b>&loader</b> maka loader yang ditentukan tersbut yang akan muncul.
<br><br>
<b>vsp_init($param);</b><br>
fitur ini sangat berguna untuk mengelabui bug refresh pada viewsource<br>
*Taruh tepat dibawah vsp_start()*<br><br>

***

# fitur (builder) v2.0.3 D4 UP

<b>Versi 2.0.3 support multi parameter!</b><br>
penggunaan DAPAT DI STACK, [Lihat contoh kode](#contoh-kode-3-builder-version-most-safe) <br>
<br>
> <b>auto resolver</b>:<br>
domain.com?unknown=unknown&home=<br>
akan di redirect ke ?home=load<br>
domain.com?home=show&abot=<br>
tidak akan di redirect ke <i>about</i> walaupun <i>about</i> sudah di set<br>
karena parent param adalah <i>home</i><br>

***

### Builder Loader

```
vsp_loader($loader_path);
```
sesuai namanya untuk ngeload, loader page/animasi.<br>

***

### Builder Type 1 (load)
```
vsp_builder( TYPE, PARAM, FILE_PATH, LOADER);
vsp_builder('load'     ,$param     ,$file_path   ,true/false);
```
<b>TYPE</b>: <br>
> <i>load</i>: tipe untuk ngeload halaman file dapat berupa JS/CSS/HTML/PHP/IMG

<b>PARAM</b>: <br>
> <i>$param</i>: domain.com/?<b>param</b>=xxx

<b>FILE_PATH</b>: <br>
> <i>$file_path</i>: sesuatu yang ingin di load/dijalankan/dilihat saat url mengaksess parameter <b>PARAM</b> diatas.

<b>LOADER</b>:<br>
> <i>true</i>: menampilkan loader, vsp_loader() HARUS DI SET terlebih dahulu<br>
<i>false</i>: blank putih tanpa loader<br>

***

### Builder Type 2 (redirect)

```
vsp_builder(TYPE ,PARAM ,URL ,ACTIVE);
vsp_builder('redirect' ,$param    ,$url_redirect ,true/false);
```

<b>TYPE</b>: <br>
> <i>redirect</i>: tipe untuk redirect PARAM terdefisini ke URL yang dituju

<b>PARAM</b>: <br>
> <i>$param</i>: domain.com/?<b>param</b>=xxx

<b>URL</b>: <br>
> <i>$url_redirect</i>: tujuan redirect

<b>ACTIVE</b>:<br>
> <i>true</i>: akan melakukan redirect sesuai PARAM & URL<br>
> <i>false</i>: redirect akan diabaikan

***

### DefaultSet
wajib ditempatkan paling bawah sebelum `vsp_kill();`<br>
menjadi aksess utama selain parameter yang sudah didefinisikan pada `vsp_builder();`<br>
yang artinya jika memasukan paramter selain yang terdefinisi, fungsi `vsp_default();` akan jalan<br>

***

### DefaultSet Type 1 (bypass/file)
```
vsp_default(<b>ACTIVE</b>,<b>FILE_PATH</b>,<b>LOAD?</b>);
vsp_default(true/false,$file_path  ,true/false);
```
<b>ACTIVE</b>:<br>
> <i>true</i>: meload file yang terdefinisi di FILE_PATH<br>
> <i>false</i>: menjalankan kode yang berada dibawah, FILE_PATH dan LOAD akan diabaikan. 

<b>FILE_PATH</b>: <br>
> <i>$file_path</i>: sesuatu yang ingin di load/dijalankan/dilihat saat url <b>SELAIN</b> parameter diatas.

<b>LOAD?</b>:<br>
> <i>true</i>: setuju untuk menjalankan file yang terdefinisi di FILE_PATH<br>
> <i>false</i>:  menjalankan kode yang berada dibawah, FILE_PATH dan LOAD akan diabaikan. 

***

### DefaultSet Type 2 (redirect)
```
vsp_default(ACTIVE,TYPE,URL);
vsp_default(true/false,"redirect"  ,$url);
```
<b>ACTIVE</b>:<br>
> <i>true</i>: akan melakukan redirect ke URL yang dituju<br>
> <i>false</i>: menjalankan kode yang berada dibawah, FILE_PATH dan LOAD akan diabaikan.

<b>TYPE</b>:<br>
> <i>redirect</i>: untuk saat ini tipe default adalah nontype(tipe1) dan redirect(tipe2).

<b>URL</b>:<br>
> <i>$url</i>: tujuan pengarahan redirect, untuk redirect ke PARAM yang sudah didefinisikan,<br>
disini hanya perlu mengisi nama param tersebut, misal pada url domain.com/?home= ,<br>
dan ingin parameter selain home di redirect ke home, berarti diisi 'home' untuk URL di set ini.

***

# contoh kode 1 (open naked version)

```
require "/viewsource_switch.php";
$param = 'about';
vsp_kill();
vsp_inspect(true);
vsp_start($param,false,__DIR__."/loader.php");
vsp_init($param);
/*kode berjalan dibawah vsp_start*/
echo 'maka kode ini akan berjalan, dan memiliki loader, kalau gakmau tinggal diganti ke false';
vsp_kill();
```

***

# contoh kode 2 (close naked version)
```
require "/viewsource_switch.php";
$param = 'about';
vsp_kill();
vsp_inspect(true);
vsp_start($param,__DIR__."/view_about.php",__DIR__."/loader.php");
vsp_init($param);
vsp_kill();
/*kode dibawah ini tidak akan berjalan, dan akan menjalankan kode view_about tersebut*/
```

***

# contoh kode 3 (builder version, most safe)
```
require __DIR__."/viewsource_clean.php";
vsp_kill();
vsp_inspect(false);
vsp_loader(__DIR__."/view/loader.html");<br>
vsp_builder('load'     ,'home'      ,__DIR__."/view/home.html"      ,true);
vsp_builder('load'     ,'about'     ,__DIR__."/view/about.html"     ,true);
vsp_builder('load'     ,'clean'     ,__DIR__."/view/clean.html"     ,false);
vsp_builder('redirect'  ,'google'    ,'https://google.com'           ,true);
vsp_default(true        ,"redirect"  ,"home");<br>
vsp_kill();
```