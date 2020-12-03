# tested
Chrome, IE, Opera, Firefox, Edge, most of modern browser<br>
viewsource clean.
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
# contoh kode 1

require "/viewsource_switch.php";<br>
vsp_inspect(true);<br>
vsp_start('about',false,\_\_DIR\__."/loader.php");<br>
/\*kode berjalan dibawah vsp_start\*/<br>
echo 'maka kode ini akan berjalan, dan memiliki loader, kalau gakmau tinggal diganti ke false';
# contoh kode 2

require "/viewsource_switch.php";<br>
vsp_inspect(true);<br>
vsp_start('about',\_\_DIR\__."/view_about.php",\_\_DIR\__."/loader.php");<br>
/\*kode dibawah ini tidak akan berjalan, dan akan menjalankan kode view_about tersebut\*/<br>