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

# fitur (builder) v2.0.3 UP

### Builder Loader

vsp_loader($loader_path);<br>
sesuai namanya untuk ngeload, loader page/animasi.<br>

### Builder Type 1 (load)

vsp_builder(<b>TYPE</b>     ,<b>PARAM</b>    ,<b>FILE_PATH</b>  ,<b>LOADER</b>);<br>
vsp_builder('load'     ,$param     ,$file_path   ,true/false);<br>
<b>TYPE</b>     ,
<b>PARAM</b>    ,
<br>
<b>FILE_PATH</b>  ,
<br>
<b>LOADER</b><br>
### Builder Type 2 (redirect)

vsp_builder(<b>TYPE</b>     ,<b>PARAM</b>    ,<b>URL</b>  ,<b>ACTIVE</b>);<br>
vsp_builder('redirect' ,$param    ,$url_redirect ,true/false);<br>

### DefaultSet Type 1 (bypass/file)

vsp_default(true/false,$file_path  ,true/false);<br>

### DefaultSet Type 2 (redirect)

vsp_default(true/false,"redirect"  ,$url);<br>


# contoh kode 1 (open naked version)

require "/viewsource_switch.php";<br>
$param = 'about';<br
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
vsp_kill();