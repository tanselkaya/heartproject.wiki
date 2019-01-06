İhtiyaç duyduğumuz yazılımlar:

Putty, SSH ve Telnet İstemcisi https://www.putty.org/
EditPlus SFTP Özellikli Editör https://www.editplus.com/

İhtiyaç duyduğumuz minimum donanım:
2 adet 1 CPU - 2 GB Memory - 20 GB SSD Ubuntu 16.04 LTS x86_64

1. İlk sunucumuza Putty kullanarak bağlanıyoruz. Eğer isterseniz bir kısayol yaratıp, "putty.exe kullanıcı@serverIP -pw şifre" şeklinde hızlıca bağlanabilirsiniz.
2. "sudo apt-get update" komutu ile sunucudaki paketleri güncelliyoruz. "sudo apt-get install build-essential git cmake libboost-all-dev" komutu ile de ihtiyaç duyduğumuz paketleri kuruyoruz. Sudo sizin yönetici hakları ile hareket etmenizi sağlar. Eğer root kullanıcısı ile bağlandıysanız, sudo emrini atlayabilirsiniz.
3. "git clone https://github.com/cryptonotefoundation/cryptonote" komutu ile cryptonote kodunun bir kopyasını sunucumuza indiriyoruz. 
4. Edit Plus programına sunucumuzun IP adresini ve kullanıcı/şifresini "FTP Settings" den ekliyoruz. Bağlantı tipini SFTP olarak seçiyoruz. Artık sunucudaki dosyaları yereldeymiş gibi düzenleyebiliriz.
5. https://cryptonotestarter.org/ sitesinden, bunun ardından yapacağımız adımları İngilizce olarak bulabilirsiniz.
6. Öncelikle src klasörü içinde CryptoNoteConfig.h dosyasını düzenleyeceğiz. Burada üreteceğimiz kripto paranın bir çok parametresi yer alıyor. 
	* CRYPTONOTE_NAME: Kripto para birimimize vereceğimiz isim.
	* MONEY_SUPPLY: Toplam para hacmi. En küçük birimi ile birlikte yazacaksınız. Örneğin, beş bin adet virgülden sonra üç hanesi olan para birimi için 5000000 yazacaksınız.
	* EMISSION_SPEED_FACTOR: Paranın ne hızda ortaya çıkacağını bu parametre ile belirleyebilirsiniz. Cryptonotestarter sitesinde bu sayının farklı değerlerinin ne sonuç verdiğini grafiksel olarak görebilirsiniz.
	* DIFFICULTY_TARGET: Hedeflenen ortalama blok süresi. 60 saniye altında verirseniz Cryptonote olmaz, varsayılan değer iki dakika yani 120 saniyedir.
	* P2P_DEFAULT_PORT: Dağıtık bir biçimde çalışacak olan yazılımların (daemon) birbirleri ile iletişim kuracağı portlar. Bu portların başka uygulamalar ile çakışmadığından emin olun. 
	* RPC_DEFAULT_PORT: Cüzdan uygulamasının daemon ile iletişim kuracağı port.
	* SEED_NODES: Kullanacağınız sunucuların adresleri.
	* MINIMUM_FEE: Sistemde gönderim için alınacak en düşük ücret. Bunun yüksek olması bir çok küçük işlemle sistemin tıkanmasını engeller.
	* CRYPTONOTE_PUBLIC_ADDRESS_BASE58_PREFIX: Adreslerinizin başında yer alacak karakterler. Bunu da Cryptonotestarter sitesinde deneyebilirsiniz. Base58 sisteminde l,i gibi karışacak harfler kullanılmaz.
	* GENESIS_COINBASE_TX_HEX: İlk bloğun içinde yer alacak değerler. Bunu ilk etapta doldurmanız gerekmiyor. Bunu ilerleyen adımlarda göreceğiz.
7. İkinci olark src/P2p/P2pNetworks.h dosyasını düzelteceğiz. CRYPTONOTE_NETWORK değeri aynı portları kullanan iki Cryptonote para birimi karşılaştığında birbirlerini tanımalarını sağlayan değer. Bunu bizim para birimimiz için farklı yapmalıyız. Kabaca bir kaç değeri değiştirmeniz yeterli olacaktır.
8. Son olarak src/CMakeList.txt dosyasını düzenleyeceğiz. Burada TARGET daemon PROPERTY OUTPUT_NAME alanına kendi para birimimizin daemon ismini yazacağız. Bunun için para adının sonuna d harfini ekleyebilirsiniz.
9. Var olan bir problem sebebiyle 64. satırı da düzenlemek gerekiyor. Bu düzemleme olmadan derlemede sorun yaşayabilirsiniz. Derleme sırasını düzeltmemiz lazım. Bu satırı da Common kelimesi Serialization ve System arasına gelecek şekilde düzeltiyoruz. Satırın olması gereken hali bu: "target_link_libraries(ConnectivityTool CryptoNoteCore Logging Crypto P2P Rpc Http Serialization Common System ${Boost_LIBRARIES})" 
9. Bu adımlar tamamlanınca Cryptonote klasöründe make komutunu çalıştırarak kodumuzu derliyoruz. Bu adım yavaş makinalarda 15 dakikaya kadar sürebilir.
10. Derleme bittikten sonra build/release/src klasörüne geliyoruz ve oluşturduğumuz daemon programını ./daemon --print-genesis-tx komutu ile çağırıyoruz. Bu bize ihtiyaç duyduğumuz başlangıç bloğunu veriyor. Bunu götürüp CryptoNoteConfig.h içinde GENESIS_COINBASE_TX_HEX karşısına kopyalıyoruz. Tekrar cryptonote klasöründe make komutunu çalıştırıyoruz.
11. Derleme tamamlandıktan sonra önce screen komutu kullanarak bağımsız bir ekran yaratıyoruz. Burada build/release/src klasörüne gelip daemon'u çalıştırıyoruz.
12. Tüm bu üstteki işlemleri ikinci sunucumuzda da tekrarlıyoruz. Bunun ardından iki daemon birbiri ile iletişime geçiyor.
13. Başlattığımız ekranları Ctrl+A ve ardından D tuşlarına basarak serbest bırakıyoruz. Ana ekranda build/release/src klasöründe simplewallet programını çalıştırıyoruz. Yeni bir cüzdan yaratma seçeneğini G ile seçiyoruz. Cüzdana bir isim ve bir şifre veriyoruz. Help komutu ile cüzdanımızda kullanabileceğimiz emirleri görüyoruz. start_mining komutu ile bu cüzdanın adresi kullanılacak şekilde madenciliği başlatıyoruz. 
14. Madencilik sonucu hak edilen coinleri harcamak için bir süre geçmesi gerekiyor. Bu süre de ayarlanabilir parametrelerden biri. Bu süre çifte harcamanın gerçekleşmesini engelliyor. Ardından gönderme yapmak için transfer 0 [hedef adres] [miktar] komutu ile para göndermeyi gerçekleştiriyoruz. 
