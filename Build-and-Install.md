To install Node-Verificator, you need to have `verf.cfg`. 
Please create this file using the following example:
```
{
  "network": "net-main",
  "key": "0x30770..................................................",
  "port": 9999,
  "cores": [
    {
      "address": "0x00fca67778165988703a302c1dfc34fd6036e209a20666969e",
      "host": "31.172.81.114",
      "port": 9999
    }
  ]
}
```
Please note: you need to enter your private key encoded base 16 in the “key” field. 
To do it, run the command: 
```
openssl ec -in test.pem -outform DER | xxd -p
```
where `test.pem` must be replaced by the file name containing your private key. Enter the resulted data in the following string:
```
"key": "0x30770.................................................."
``` 
where `"0x30770......................"` must be replaced by your value. 
For more details about encryption, please read the [article](https://developers.metahash.org/hc/en-us/articles/360003167873-Metahash-key-encryption).

The next step to install Node-Verificator is running the commands:
```
git clone https://github.com/metahashorg/Node-Verificator.git
cd Node-Verificator
mkdir build 
cd build
cmake ..
make
cd bin
./verf_service ./verf.cfg
```
After running these commands, Node-Verificator will be launched.
