Для установки Node-Verificator предварительно вам понадобится файл `verf.cfg`
Необходимо создать его самостоятельно, по следующему образцу:
```
{
  "network": "net-main",
  "key": "0x30770..................................................",
  "port": 9999,
  "cores": [
    {
      "network": "net-test",
      "host": "142.93.128.27",
      "port": 9999
    }
  ]
}
```
При этом в поле "key" надо вставить ваш приватный ключ закодированный base16. 
Для этого выполните команду:
```
openssl ec -in test.pem -outform DER | xxd -p
```
где `test.pem` замените на имя файла с вашим приватным ключом. Результат выполнения данной команды необходимо вставить в файл в строку 
```
"key": "0x30770.................................................."
``` 
заменив значение "0x30770......................" на свое.
Подробнее о кодировании вы можете прочитать в [статье](https://developers.metahash.org/hc/en-us/articles/360003167873-Metahash-key-encryption).

Далее для установки Node-Verificator вам необходимо выполнить следующую последовательность команд:
```
git clone https://github.com/metahashorg/Node-Verificator.git
cd Node-Verificator
mkdir build 
cd build
cmake ..
make
cd bin
./verf_service verf.cfg
```
После выполнения всех команд Node-Verificator будет запущен.
