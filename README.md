# WLED Talker Readme

GO integration with Forza for WLED tachometer

## Dependencies | Required Parts

- A compatible [Aircoookie/WLED](https://github.com/Aircoookie/WLED) device, esp32, esp8266 etc
- A individually addressable RGB led strip

## Running Locally

`go get [github.com/ill-melon/WLED_Talker](https://github.com/ill-melon/WLED_Talker)`

### Forza Setup
Open Forza, go to hud and gameplay, turn data output on and set ip address and port to the ip of the device running WLED whisperer and the port you set (default is 1337)

Run the following command:
```bash
go run cmd/forzatachometer/main.go --host-ip 192.168.1.63 --wled-ip 192.168.1.89 --led-count 72

# or 

go install ./... && forzatachometer --host-ip 192.168.1.63 --wled-ip 192.168.1.89 --led-count 72
```
