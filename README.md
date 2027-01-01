
### 1. Generate the SSH Key

```bash
ssh-keygen -t ed25519 -C "raniv2057@gmail.com"
```

### 2. Add the Key to the SSH Agent


```bash
eval "$(ssh-agent -s)"
```

```bash
ssh-add ~/.ssh/id_ed25519
```

### 3. Add the Public Key to GitHub


```bash
cat ~/.ssh/id_ed25519.pub
```


### 4. Test the Connection


```bash
ssh -T git@github.com
```

### 5. Local Manifests (Branch `main`)

Repository ini menyimpan satu folder per ROM di branch `main`. Gunakan `<rom>/device_manifest.xml` sesuai ROM yang ingin di-build (atau gunakan `build_roms.sh` yang otomatis memilih foldernya):

```bash
git clone --depth 1 -b main git@github.com:Codename-riho/topaz_manifest.git .topaz_manifest
mkdir -p .repo/local_manifests
cp .topaz_manifest/<rom>/device_manifest.xml .repo/local_manifests/device_manifest.xml
```

| Folder (`<rom>`) | ROM | Android | Device Tree |
|---|---|---|---|
| `axion/` | AxionOS | 16 (`lineage-23.2`) | `Codename-riho` mirror (`axion-dt`) |
| `lunaris/` | Lunaris AOSP | 16 (`16.2`) | `Codename-riho` mirror (`16-libperfmgr`) |
| `evolution/` | Evolution X | 17 (`cnb`) | `Codename-riho` mirror (`evolution-dt`) |
| `infinity/` | Project Infinity X | 17 | `Codename-riho` mirror (`infinityx-dt`) |
| `mist/` | Mist OS | 16 (`16.2`) | `Codename-riho` mirror (`mist-dt`) |
| `lineage/` | LineageOS | 17 (`lineage-24.0`) | `Codename-riho` mirror (`17`) |
| `halcyon/` | Halcyon OS | 17 (`17.0`) | `Codename-riho` mirror (`halcyon`) |
| `penguin/` | PenguinOS | 17 (`celerity`) | `Codename-riho` mirror (`halcyon`) |
| `crdroid/` | crDroid | 17 (`17.0`) | `Codename-riho` mirror (`17`) |
| `pixelos/` | PixelOS | 17 QPR2 (`seventeen-qpr2`) | `Codename-riho` mirror (`17`) |
| `synkaeon/` | Synkaeon | 17 (`cnb`) | `Codename-riho` mirror (`17`) |
| `derpfest/` | DerpFest | 17 | `Codename-riho` mirror (`ansh-17`) |
| `clover/` | The Clover Project | 17 | `Codename-riho` mirror (`clover-17`) |

*(File `device_manifest.xml` di root berfungsi sebagai template generik Android 17. Semua manifest memakai `Codename-riho/android_hardware_dolby` branch `lunaris`.)*

Perubahan dari mirror `Codename-riho` (remote `tsar`): `proprietary_vendor_xiaomi_tapas`, `android_device_xiaomi_tapas-kernel`, `android_device_xiaomi_tapas-miuicamera`, dan `android_vendor_xiaomi_tapas-miuicamera` kini diambil dari mirror Codename-riho (sebelumnya SM6225-Android-Playground/GitLab). Semua device tree kini dari `Codename-riho/android_device_xiaomi_tapas` (remote `tsar`): branch `17` untuk manifest generik, `lineage/`, `crdroid/`, `pixelos/`, `synkaeon/`, dan branch ROM-spesifik `axion-dt`, `evolution-dt`, `infinityx-dt`, `mist-dt`, `halcyon`, `clover-17`, `16-libperfmgr` untuk ROM masing-masing. Branch `17` milik ansh-m14x (dipakai DerpFest) diganti nama menjadi `ansh-17` agar tidak bentrok dengan branch `17` TapasKitchen di repo yang sama. Dari `TapasKitchen/local_manifests` ditambahkan proyek opsional kernel source (`kernel/xiaomi/tapas`, grup `tapas-kernel-source`, aktifkan dengan `repo init -g tapas-kernel-source`). HAL SM6225 (`android_hardware_qcom-caf_sm6225_*`), `android_device_qcom_sepolicy_vndr_sm6225`, `android_hardware_xiaomi` (branch `lineage-24.0` untuk ROM A17, `lineage-23.2` untuk ROM A16; Lunaris tetap `sixteen-qpr2` dari belowzeroiq), dan `frameworks/opt/telephony` kini juga dari mirror Codename-riho (remote `tsar`); telephony memakai branch `17` untuk ROM A17 dan `lineage-23.2` untuk ROM A16, menggantikan telephony bawaan ROM lewat `remove-project`.
