1. Запустить андройд эмулятор.
2. Запустить приложение имя пакета которого хотим узнать.
3. В командной строке ввести `adb shell dumpsys window | find "mCurrentFocus"`
4. В результате работы команды будет выведено что-то похожее на это:   
`mCurrentFocus=Window{fa1b701 u0 com.fi.hostaway/com.hostaway.MainActivity}`
5. Теперь можно установить параметры драйвера Appium:  
`{
 "appPackage": "com.fi.hostaway",   
 "appActivity": "com.hostaway.MainActivity"
}`