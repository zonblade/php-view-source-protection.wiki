# tested
Chrome, IE, Opera, Firefox, Edge, most of modern browser<br>
viewsource clean.<br>
*Untuk mengelabui refresh bug milik firefox, gunakan vsp_kill() di awal kode dibawah require dan di akhir kode.*<br>
*abaikan PHP warning tentang session*<br><br>

# fitur (naked) v2.0.2 UP
<b>vsp_inspect(true/false)</b><br>
jika <b>true</b> maka F12 dan klik kanan akan ter-disable.
<br><br>
<b>vsp_start($param,false/$dir,false/$loader);</b><br>
<b>$param</b> = contoh domain.com/?PARAM < misal diisi <i>about</i><br>
<b>false/$dir</b> = jika <i>false</i> maka kode yang berada dibawah <u>vsp_start</u> akan berjalan<br>
jika mengisi <b>&dir</b> maka path yang ditentukan tersbut yang akan muncul.<br>
<b>false/$loader</b> = jika <i>false</i> maka view loader kalian tidak akan berjalan<br>
jika mengisi <b>&loader</b> maka loader yang ditentukan tersbut yang akan muncul.
<br><br>
<b>vsp_init($param);</b><br>
fitur ini sangat berguna untuk mengelabui bug refresh pada viewsource<br>
*Taruh tepat dibawah vsp_start()*<br><br>

# fitur (builder) v2.0.3 D4 UP

<b>Versi 2.0.3 support multi parameter!</b><br>
penggunaan DAPAT DI STACK, [Lihat contoh kode](#contoh-kode-3-builder-version-most-safe) <br>
<br>
<b>auto resolver</b>:<br>
domain.com?unknown=unknown&home=<br>
akan di redirect ke ?home=load<br>
domain.com?home=show&abot=<br>
tidak akan di redirect ke <i>about</i> walaupun <i>about</i> sudah di set<br>
karena parent param adalah <i>home</i><br>

### Builder Loader

vsp_loader($loader_path);<br>
sesuai namanya untuk ngeload, loader page/animasi.<br>

### Builder Type 1 (load)

vsp_builder(<b>TYPE</b>     ,<b>PARAM</b>    ,<b>FILE_PATH</b>  ,<b>LOADER</b>);<br>
vsp_builder('load'     ,$param     ,$file_path   ,true/false);<br>
<b>TYPE</b>: <br>
<i>load</i> -> tipe untuk ngeload halaman file dapat berupa JS/CSS/HTML/PHP/IMG
<br>
<b>PARAM</b>: <br>
<i>$param</i> -> domain.com/?<b>param</b>=xxx
<br>
<b>FILE_PATH</b>: <br>
<i>$file_path</i> -> sesuatu yang ingin di load/dijalankan/dilihat saat url mengaksess parameter <b>PARAM</b> diatas.
<br>
<b>LOADER</b>:<br>
<i>true</i> -> menampilkan loader, vsp_loader() HARUS DI SET terlebih dahulu<br>
<i>false</i> -> blank putih tanpa loader<br>
### Builder Type 2 (redirect)

vsp_builder(<b>TYPE</b>     ,<b>PARAM</b>    ,<b>URL</b>  ,<b>ACTIVE</b>);<br>
vsp_builder('redirect' ,$param    ,$url_redirect ,true/false);<br>
<b>TYPE</b>: <br>
<i>redirect</i> -> tipe untuk redirect PARAM terdefisini ke URL yang dituju
<br>
<b>PARAM</b>: <br>
<i>$param</i> -> domain.com/?<b>param</b>=xxx
<br>
<b>URL</b>: <br>
<i>$url_redirect</i> -> tujuan redirect
<br>
<b>ACTIVE</b>:<br>
<i>true</i> -> akan melakukan redirect sesuai PARAM & URL<br>
<i>false</i> -> redirect akan diabaikan<br>

### DefaultSet
wajib ditempatkan paling bawah sebelum vsp_kill();<br>
menjadi aksess utama selain parameter yang sudah didefinisikan pada vsp_builder();<br>
yang artinya jika memasukan paramter selain yang terdefinisi, fungsi vsp_default() akan jalan<br>

### DefaultSet Type 1 (bypass/file)

vsp_default(<b>ACTIVE</b>,<b>FILE_PATH</b>,<b>LOAD?</b>);<br>
vsp_default(true/false,$file_path  ,true/false);<br>
<br>
<b>ACTIVE</b>:<br>
<i>true</i> -> meload file yang terdefinisi di FILE_PATH<br>
<i>false</i> -> menjalankan kode yang berada dibawah, FILE_PATH dan LOAD akan diabaikan. 
<br>
<b>FILE_PATH</b>: <br>
<i>$file_path</i> -> sesuatu yang ingin di load/dijalankan/dilihat saat url <b>SELAIN</b> parameter diatas.
<br>
<b>LOAD?</b>:<br>
<i>true</i> -> setuju untuk menjalankan file yang terdefinisi di FILE_PATH<br>
<i>false</i> -> menjalankan kode yang berada dibawah, FILE_PATH dan LOAD akan diabaikan. 
### DefaultSet Type 2 (redirect)

vsp_default(<b>ACTIVE</b>,<b>TYPE</b>,<b>URL</b>);<br>
vsp_default(true/false,"redirect"  ,$url);<br>
<br>
<b>ACTIVE</b>:<br>
<i>true</i> -> akan melakukan redirect ke URL yang dituju<br>
<i>false</i> -> menjalankan kode yang berada dibawah, FILE_PATH dan LOAD akan diabaikan.
<br>
<b>TYPE</b>:<br>
<i>redirect</i> -> untuk saat ini tipe default adalah nontype(tipe1) dan redirect(tipe2).
<br>
<b>URL</b>:<br>
<i>$url</i> -> tujuan pengarahan redirect, untuk redirect ke PARAM yang sudah didefinisikan,<br>
disini hanya perlu mengisi nama param tersebut, misal pada url domain.com/?home= ,<br>
dan ingin parameter selain home di redirect ke home, berarti diisi 'home' untuk URL di set ini.

# contoh kode 1 (open naked version)

require "/viewsource_switch.php";<br>
$param = 'about';<br>
vsp_kill();<br>
vsp_inspect(true);<br>
vsp_start($param,false,\_\_DIR\_\_."/loader.php");<br>
vsp_init($param);<br>
/\*kode berjalan dibawah vsp_start\*/<br>
echo 'maka kode ini akan berjalan, dan memiliki loader, kalau gakmau tinggal diganti ke false';<br>
vsp_kill();<br><br>
# contoh kode 2 (close naked version)

<br>
require "/viewsource_switch.php";<br>
$param = 'about';<br>
vsp_kill();<br>
vsp_inspect(true);<br>
vsp_start($param,__DIR__."/view_about.php",__DIR__."/loader.php");<br>
vsp_init($param);<br>
vsp_kill();<br>
/*kode dibawah ini tidak akan berjalan, dan akan menjalankan kode view_about tersebut*/<br>
<br>

# contoh kode 3 (builder version, most safe)

<br>
penjelasan ada diatas.
<br>
require __DIR__."/viewsource_clean.php";<br>
vsp_kill();<br>
vsp_inspect(false);<br>
vsp_loader(__DIR__."/view/loader.html");<br>
vsp_builder('load'     ,'home'      ,__DIR__."/view/home.html"      ,true);<br>
vsp_builder('load'     ,'about'     ,__DIR__."/view/about.html"     ,true);<br>
vsp_builder('load'     ,'clean'     ,__DIR__."/view/clean.html"     ,false);<br>
vsp_builder('redirect'  ,'google'    ,'https://google.com'           ,true);<br>
vsp_default(true        ,"redirect"  ,"home");<br>
vsp_kill();`