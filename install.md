![G3mFOL1W4AEGgL-](https://github.com/user-attachments/assets/fdaa3a7a-c185-485c-aba2-59ef6eab9028)

Spot Agent Kurulum Rehberi (Ubuntu) Linux (Ubuntu 20, 22, 24)

Kuruluma geçmeden önce terminali arka planda çalıştırmak için screen kurulumu gerçekleştirelim.

```bash
sudo apt install screen -y
```

Sistem Paketlerini Güncelle

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install curl git python3 python3-venv python3-dev build-essential portaudio19-dev ffmpeg -y
```
UV Paket Yöneticisini Yükle

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
export PATH="$HOME/.local/bin:$PATH"
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc
uv --version
```
OM1 Projesini Klonla

```bash
git clone https://github.com/openmind/OM1.git
cd OM1
git submodule update --init
```

<img width="814" height="102" alt="Ekran Resmi 2025-10-21 01 48 40" src="https://github.com/user-attachments/assets/1dfeb41d-584b-4a31-aba7-c7adbd02f810" />

Sanal Ortam Oluşturma

```bash
uv venv
```
<img width="368" height="59" alt="Ekran Resmi 2025-10-21 00 44 13" src="https://github.com/user-attachments/assets/2dbe2dbb-77e8-472e-9518-1a46f613118e" />

Sanal ortam oluşturulduğunda şu tarz bir çıktı alacaksınız.

https://portal.openmind.org adresine giderek kredi yüklemesi yapmanız gerekiyor. Kredi olmadan API anahtarı maalesef çalışmamaktadır.

<img width="1332" height="512" alt="Ekran Resmi 2025-10-21 00 50 33" src="https://github.com/user-attachments/assets/46ebb314-5093-4f58-ba66-f812e837658c" />

Aldğınız API anahtarını kopyalayın.

```bash
cd ~/OM1
```
Örnek env.example dosyasını düzenleyip içerisine kopyalayın

```bash
mv env.example .env
nano .env
```
<img width="641" height="161" alt="Ekran Resmi 2025-10-21 01 49 46" src="https://github.com/user-attachments/assets/6564f808-539e-4409-bf91-0ae216c7ca67" />


CTRL + X ardından Y ve enter tuşu ile kaydedip çıkın.

Screen penceresi açmak ve terminal ekranını arka planda çalıştırmak için

```bash
screen -S openmind
```

Spot Agent'i çalıştırın

```bash
uv run src/run.py spot
```

İlk çalıştırıldğından dolayı bağımılıklar yüklenecek bir kaç dakika sürebilir. 

<img width="901" height="341" alt="Ekran Resmi 2025-10-21 00 49 43" src="https://github.com/user-attachments/assets/f7bdedce-d0e3-4f15-9e29-6dd42c3f2de4" />

Bağımlılılar yüklendiğinde loglar akmaya başlayacaktır.

<img width="1664" height="806" alt="Ekran Resmi 2025-10-21 00 51 14" src="https://github.com/user-attachments/assets/67bf5ae9-220b-4b40-b762-88ebc0dface1" />

Terminal Ekranından ayrılmak için

```bash
CTRL + A - D
```

Terminal ekranına tekrar bağlanmak için

```bash
screen -r openmind
```
Terminal ekranını komple kapatmak için

```bash
screen -X -S openmind quit
```
Olası bir hata ve sunucu problemlerinde tekrar çalıştırmak için terminal ekranına girip.

```bash
uv run src/run.py spot
```

Komutunu kullanabilirsiniz.

Silmek isterseniz

Sanal ortamları kaldırma

```bash
cd ~
rm -rf ~/OM1
rm -rf .venv
rm -rf ~/.cache/uv
```

Projeyi silme

```bash
cd ~
rm -rf ~/OM1
```


