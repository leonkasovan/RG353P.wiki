# Download core
`https://github.com/christianhaitian/retroarch-cores/tree/master/aarch64`  
`https://buildbot.libretro.com/nightly/android/latest/arm64-v8a/`  
`https://oph.mdrjr.net/meveric/other/testing/arm64-cores/new/`  

# Install core
1. Copy core file to cd ~/usr/lib/libretro/~  

# Register system to emulationstation
`nano /userdata/system/configs/emulationstation/es_systems_nds.cfg`   
```
<system>
	<fullname>Nintendo DS</fullname>
	<name>nds</name>
	<manufacturer>Nintendo</manufacturer>
	<release>2001</release>
	<hardware>console</hardware>
	<path>/userdata/roms/nds</path>
	<extension>.nds .zip .7z</extension>
	<command>python /usr/lib/python3.9/site-packages/configgen/emulatorlauncher.py %CONTROLLERSCONFIG% -system %SYSTEM% -rom %ROM%</command>
	<platform>nds</platform>
	<theme>nds</theme>
	<emulators>
	<emulator name="libretro">
	<cores>
		<core>melonds</core>
		<core default="true">desmume2015</core>
	</cores>
	</emulator>
	</emulators>
</system>
```