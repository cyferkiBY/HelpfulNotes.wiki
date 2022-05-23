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


