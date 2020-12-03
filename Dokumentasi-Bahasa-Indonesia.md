## Tested
NATIVE

## Cara Penggunaan viewsource_noparam
<br>
cocok untuk website single page<br>
maupun desain kode standalone tanpa parameter<br>
<br>
contoh struktur kode:
<br><br>
require __DIR__."/viewsource_noparam.php";<br>
<br>
$protect = new vsp();<br>
$protect->render_opt(true/false,$path,$key);<br>
$protect->render_load();<br>
$protect->inspect(true);<br>
$protect->loader($loader,0); <br>
$protect->start();<br>
$protect->stop();<br>

<br><br>
$syntax = new vsp();<br>
<i>seperti biasa kalau mau pakai class</i><br><br>


$protect->render_opt(true/false,$path,$key);<br>
<b>true/false</b> : true jika ingin melakukan metode render menggunakan JS,<br> false jika ingin melakukan render tanpa JS.<br>
<b>$path</b> : adalah dimana view website mu!.<br>
<b>$key</b> : definisikan keymu disini.<br><br>

$protect->render_load();<br>
untuk meload render yang sudah ditentukan<br><br>

<u>$syntax->loader(<b>$loader_path</b>,<b>$time</b>);</u><br>
<b>$loader_path</b> : adalah dimana view UI loadermu.<br>
<b>$time</b> : adalah seberapa lama loader tersebut muncul sebelum melakukan reload.<br><br>

<u>$syntax->start();</u><br>
<i>jelas untuk memulai perlindungannya, taruh dibawah loader!</i><br><br>


<u>$syntax->inspect(true/false);</u><br>
jika <b>true</b> maka F12 dan Klik Kanan tidak akan bekerja, taruh diatas close dibawah kode html<br>
jika <b>false</b> ya sebaliknya, dideletepun juga default <i>false</i><br><br>


<u>$syntax->close();</u><br>
untuk menutup skirp, !penting
<br><br>
## Cara penggunaan viewsource_protect (depreciated)
cocok untuk website yang menyediakan view berdasarkan $_GET<br>
<br>jangan lupa di require sebelum jalanin<br>
require \_\_DIR\_\_."/viewsource_protect.php";<br>
view_source_lock($var,$get_param,$get_value,$view_path,$load,$error);
<br>
<br>
<b>$var</b> : true/false, kalau true aktif kalau false ya gak aktif,<br>
<b>$get_param</b> : domain.com/?PARAM= , nah dapetin param nya ini.<br>
<b>$get_value</b> : domain.com/?PARAM=VALUE, dapetin valuenya ini,<br>
contoh kalau halaman mau ditampilkan pada domain.com/?<b>halaman=home</b><br>
maka $get_param adalah <i>halaman</i>,<br>
dan $get_value adalah <i>home</i><br>
<b>$view_path</b> : path halaman yang ingin ditampilkan<br>
<b>$load</b> : path tampilan ui load yang ingin ditampilkan, jika ingin dikosongkan harap isi <i>null</i><br>
<b>$error</b> : path tampilan ui error atau 404, wajib diisi.
<br>
<br>