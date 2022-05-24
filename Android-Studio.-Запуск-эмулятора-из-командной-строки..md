Для запуска эмулятора из командной строки необходимо:
1. Проверить есть ли системная переменная окружения: `"ANDROID_HOME" = C:\Users\Lenovo\AppData\Local\Android\Sdk`.
2. Перейти в папку: `cd %ANDROID_HOME%/emulator`.
3. Для просмотра всех доступных устройств в командной строке выполнить команду `emulator -list-avds`.
4. Для запуска из командной строки эмулятора с именем *Pixel_XL_API_30_1* необходимы выполнить команду: `emulator -avd Pixel_XL_API_30_1`. 

Таким образом bat-файл для запуска может выглядеть следующим образом:  
`cd %ANDROID_HOME%/emulator`  
`emulator -list-avds`  
`emulator -avd Pixel_XL_API_30_1`  
`pause`  

Для запуска из командной строки инсталляции apk в эмуляторе необходимо:
1. Запустить эмулятор.
2. Когда эмулятор загрузится выполнить `adb install <path-to-your-APK>`.

Для запуска уже проинсталлированной программы необходимо:
1. Запустить эмулятор.
2. Когда эмулятор загрузится выполнить `adb shell am start -a android.intent.action.MAIN -n <package>/<activity class>`.  
Имя пакета и класса можно узнать [так](https://github.com/cyferkiBY/HelpfulNotes/wiki/Appium.-%D0%9F%D0%BE%D0%BB%D1%83%D1%87%D0%B5%D0%BD%D0%B8%D0%B5%D0%BC-%D0%B8%D0%BC%D0%B5%D0%BD%D0%B8-%D0%BF%D0%B0%D0%BA%D0%B5%D1%82%D0%B0-%D0%BF%D1%80%D0%B8%D0%BB%D0%BE%D0%B6%D0%B5%D0%BD%D0%B8%D1%8F.).

Для удаления проинсталлированной программы:  
1. Запустить эмулятор.
2. 'adb uninstall <your-package-name>'.

Например, bat-файл для деинсталляции/инсталляции/запуска будет выглядеть так:  
`adb uninstall com.fi.hostaway`  
`adb install D:\apk\app-release.apk`   
`adb shell am start -a android.intent.action.MAIN -n com.fi.hostaway/com.hostaway.MainActivity`  





