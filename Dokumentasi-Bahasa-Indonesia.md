### Cara Penggunaan viewsource_noparam
<hr>
contoh kode:
<br><br>

require \_\_DIR\_\_."/viewsource_noparam.php";<br>
$protect = new vsp();<br>
$protect->loader($loader_path,$time);<br>
$protect->start();<br>
/* kode view/HTML mu disini */<br>
$protect->inspect(true);<br>
$protect->stop();<br>
<hr>
$syntax = new vsp();<br>
<i>seperti biasa kalau mau pakai class</i>
<br><br>
<u>$syntax->loader(<b>$loader_path</b>,<b>$time</b>);</u><br>
<b>$loader_path</b> : adalah dimana view UI loadermu.<br>
<b>$time</b> : adalah seberapa lama loader tersebut muncul sebelum melakukan reload.
<br><br>
<u>$syntax->start();</u><br>
<i>jelas untuk memulai perlindungannya, taruh dibawah loader!</i>
<br><br>
<u>$syntax->inspect(true/false);</u><br>
jika <b>true</b> maka F12 dan Klik Kanan tidak akan bekerja, taruh diatas close dibawah kode html<br>
jika <b>false</b> ya sebaliknya, dideletepun juga default <i>false</i>
<br><br>
<u>$syntax->close();</u><br>
untuk menutup skirp, !penting