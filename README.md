# FPGA Tabanlı RISC-V Sistem Programlama Projesi

Bu proje, **Gowin GW1NR-9** FPGA (Tang Nano 9K) üzerinde çalışan, **PicoRV32** RISC-V yumuşak çekirdeği (soft-core) tabanlı bir gömülü sistemin VHDL ile tasarımını ve UART üzerinden program yükleme (bootloader) mekanizmasını içerir. Sistem Programlama dersi kapsamında geliştirilmiştir.

## 📋 Proje Özeti

Sistem; bir buton girişini okuyup LED çıkışlarını kontrol eden basit bir assembly programını, UART haberleşme hattı üzerinden FPGA'ye yükleyen ve PicoRV32 çekirdeğinde çalıştıran uçtan uca bir donanım/yazılım tasarımıdır.

## ✨ Özellikler

- **RISC-V Çekirdeği:** PicoRV32 soft-core üzerinde makine kodu çalıştırma
- **UART Haberleşme:** Bilgisayardan FPGA'ye seri port üzerinden program yükleme (RX/TX modülleri)
- **Bootloader (Loader FSM):** UART'tan gelen makine kodunu belleğe yazan durum makinesi
- **Assembly Programı:** Buton kontrol döngüsü, debounce (sıçrama giderme) mantığı ve LED sürme rutinleri
- **Sembol Tablosu ve Opcode Tablosu:** Assembly programının adres ve komut çözümlemesi için yardımcı dokümanlar
- **Sentez ve Yerleştirme/Yönlendirme (Place & Route) Raporları:** Gowin EDA araçları ile üretilen kaynak kullanımı, pin ataması ve zamanlama raporları

## 🗂️ Proje Yapısı

```
├── system_top.vhd                    # Üst seviye (top-level) VHDL modülü
├── uart_rx.vhd                       # UART alıcı modülü
├── loader_fsm.vhd                    # UART'tan gelen kodu belleğe yükleyen durum makinesi
├── main3.asm                         # Buton/LED kontrol assembly kaynak kodu
├── makine_kodu.hex                   # Derlenmiş makine kodu (PicoRV32'ye yüklenir)
├── opcode_tablosu.txt                # Kullanılan RISC-V opcode'larının tablosu
├── fonk_symbol.txt                   # Assembly fonksiyon/etiket-adres sembol tablosu
├── device.cfg                        # Modül bazlı kaynak kullanım raporu (HTML)
├── fpga_project.fs                   # Bitstream üretim ayarları
├── fpga_project.prj                  # Gowin proje/derleme ayarları (JSON)
├── fpga_project.rpt.txt              # Yerleştirme ve yönlendirme (P&R) log raporu
├── fpga_project.timing_paths         # Pin raporu (HTML)
├── fpga_project_process_config.json  # Derleme süreci konfigürasyonu
├── fpga_project_syn_resource.html    # Sentez kaynak kullanım raporu
├── fpga_project_tr_cata.html         # Zamanlama analizi kataloğu
├── fpga_project_tr_content.html      # Zamanlama analizi detay raporu
├── fpga_project.tr.html              # Zamanlama raporu (HTML)
└── rtl_parser.result / rtl_parser_arg.json  # RTL ayrıştırıcı çıktıları
```

## 🛠️ Kullanılan Araçlar / Teknolojiler

- **Donanım:** Gowin GW1NR-9 (GW1NR-LV9QN88PC6/I5) FPGA
- **EDA Aracı:** Gowin EDA (GowinSyn sentez motoru, V1.9.12.02)
- **Donanım Tanımlama Dili:** VHDL (VHDL-1993 standardı)
- **İşlemci Çekirdeği:** PicoRV32 (RISC-V)
- **Haberleşme:** UART (LVCMOS33 seviyelerinde RX/TX pinleri)

## 🔌 Pin Bağlantıları (Özet)

| Sinyal | Yön | Açıklama |
|--------|-----|----------|
| `clk` | in | Sistem saati |
| `rstn_btn` | in | Reset butonu (aktif düşük) |
| `rx_pin` | in | UART alıcı hattı |
| `tx_pin` | out | UART verici hattı |
| `buton_giris` | in | Kullanıcı kontrol butonu |
| `led[0:5]` | out | LED çıkışları |

## 🚀 Kullanım

1. Gowin EDA ile projeyi açın ve sentezleyin.
2. `fpga_project.fs` bitstream dosyasını FPGA'ye programlayın.
3. Seri port üzerinden `makine_kodu.hex` içeriğini UART üzerinden gönderin; `loader_fsm` bu veriyi belleğe yazacaktır.
4. Program otomatik olarak PicoRV32 üzerinde çalışmaya başlar; buton girişine göre LED'ler kontrol edilir.



## 📄 Lisans

Bu proje eğitim amaçlı geliştirilmiştir.
