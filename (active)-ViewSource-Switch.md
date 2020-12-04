# tested
Chrome, IE, Opera, Firefox, Edge, most of modern browser<br>
viewsource clean.<br>
*Untuk mengelabui refresh bug milik firefox, gunakan vsp_kill() di awal kode dibawah require dan di akhir kode.*<br>
*abaikan PHP warning tentang session*<br><br>

# fitur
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
# contoh kode 1

require "/viewsource_switch.php";<br>
$param = 'about';
vsp_kill();<br>
vsp_inspect(true);<br>
vsp_start($param,false,\_\_DIR\_\_."/loader.php");<br>
vsp_init($param);<br>
/\*kode berjalan dibawah vsp_start\*/<br>
echo 'maka kode ini akan berjalan, dan memiliki loader, kalau gakmau tinggal diganti ke false';<br>
vsp_kill();<br><br>
# contoh kode 2

<br>
require "/viewsource_switch.php";<br>
$param = 'about';
vsp_kill();<br>
vsp_inspect(true);<br>
vsp_start($param,__DIR__."/view_about.php",__DIR__."/loader.php");<br>
vsp_init($param);<br>
vsp_kill();<br>
/*kode dibawah ini tidak akan berjalan, dan akan menjalankan kode view_about tersebut*/<br>