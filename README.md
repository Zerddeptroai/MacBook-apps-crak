Install : 



		xattr -cr "Macs Fan Control.app"
		codesign --force --sign - --identifier com.crystalidea.macsfancontrol.smcwrite "Macs Fan Control.app/Contents/Library/LaunchServices/com.crystalidea.macsfancontrol.smcwrite"
		codesign --force --sign - "Macs Fan Control.app/Contents/Frameworks/"*.framework
		codesign --force --sign - "Macs Fan Control.app/Contents/PlugIns/platforms/"*.dylib
		codesign --force --sign - "Macs Fan Control.app/Contents/PlugIns/styles/"*.dylib
		codesign --force --sign - "Macs Fan Control.app"
		open "Macs Fan Control.app"	
