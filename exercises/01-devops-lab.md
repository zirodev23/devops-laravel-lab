# DevOps laboratorija soli pa solim (Windows 11 + WSL2)

## Kur mēs nonāksim

Kursa beigās tavā datorā darbosies viss, kas vajadzīgs nelielai izstrādes
komandai. Tu to būsi salicis pats, gabalu pa gabalam:

```
 ┌──────────────────── tavs dators (Windows 11 + WSL2 + Docker) ────────────────────┐
 │                                                                                  │
 │  ~/projects/devops-laravel-app ──git push──▶ Gitea ──▶ Runner (CI uzdevumi)      │
 │  (tavs kods)                                 :3000     stils · analīze · testi   │
 │                                                              │ docker push       │
 │                                                              ▼                   │
 │                                                         Reģistrs :5000           │
 │                                                              │ docker pull       │
 │                                    Deploy (pogas klikšķis) ──┴──ssh──▶ VPS       │
 │                                                                       :8080      │
 └──────────────────────────────────────────────────────────────────────────────────┘
```

Kā tas izskatīsies ikdienā. Tu izmaini vienu rindu kodā un atver *pull request*.
Gitea pati palaiž testus un parāda zaļu ✔ vai sarkanu ❌. Pēc apvienošanas CI
uzbūvē Docker attēlu un nogādā to reģistrā. Tu nospied **Deploy**, un pēc
minūtes jaunā versija strādā "serverī" adresē http://localhost:8080. Ja kaut kas
salūzt, tu vienā minūtē atgriez iepriekšējo versiju.

Šīs sistēmas daļas ir tās pašas, ko izmanto īstos uzņēmumos. Tikai GitHub vietā
ir Gitea, un mākoņa servera vietā ir konteineris, kas izliekas par serveri.
19. uzdevumā tu to pašu konveijeru vērsīsi pret īstu serveri.

**Kāpēc būvēt ar rokām?** Laboratorijai ir skripts, kas visu izdara vienā
komandā. Taču, ja tu to tikai palaid, tu nezini, kas ir iekšā. Tāpēc 6A uzdevumā
tu katru daļu izveidosi pats: atslēgas, serverus, lietotāju, CI izpildītāju,
repozitoriju un noslēpumus. Kad kaut kas vēlāk salūzīs, tu zināsi, kur meklēt.
6B uzdevumā tu to pašu automatizēsi, un tad skripts tev vairs nebūs melnā kaste.

## Kā strādāt ar šiem uzdevumiem

### Kā mācīties, nevis tikai kopēt

Pirms katras svarīgas komandas uzraksti vienu teikumu: "es domāju, ka notiks X".
Pēc tam salīdzini to ar to, kas notika. Ja tu tikai izpildi komandu, tu iemācies
komandu. Ja paredzi un salīdzini, tu iemācies sistēmu.

Turi atvērtu failu `~/projects/piezimes.md` un katram uzdevumam pieraksti trīs rindas:

```markdown
### 13. uzdevums
- Paredzēju: ...
- Notika: ...
- Kāpēc tā: ...
```

Svarīgākā ir trešā rinda. Dienas beigās izstāsti 60 sekundēs, ko šodien izveidoji,
neskatoties šajā failā. Ja pieķer sevi pie frāzes "tur tas skripts kaut ko izdara",
uzdevums ir izpildīts, bet vēl nav saprasts.

Kļūdas ir labākā daļa. Ja kaut kas salūza un tu to salaboji, tu iemācījies vairāk
nekā tad, ja viss izdevās pirmajā reizē.

### Uzdevumu uzbūve

Pildi uzdevumus **pēc kārtas**, jo katrs balstās uz iepriekšējo. Katram uzdevumam ir:

- 🎯 **Mērķis**: ko tu iemācīsies
- 🛠 **Soļi**: kas jādara
- ✅ **Pārbaude**: kā zināt, ka uzdevums izpildīts
- ❓ **Jautājumi**: pieraksti īsas atbildes savās piezīmēs
- ⚡ **Bieža kļūda**: vieta, kur cilvēki visbiežāk iestrēgst
- 🔬 **Padziļināti**: pēc izvēles, ja gribi saprast dziļāk

**Ja laika ir maz.** Visa laboratorija aizņem apmēram 14 stundas. Neizlaid 6A, 11,
12 un 15: tie ir laboratorijas mugurkauls. Ja jāsaīsina, izlaid šādā secībā:
19. uzdevums, 20. uzdevums, 9. uzdevuma 5. solis, 17. uzdevums.

> **Apzīmējumi**
> `PS>` nozīmē **Windows PowerShell** komandu.
> `$` nozīmē **Ubuntu (WSL)** termināļa komandu.
> Izpildi komandas pa vienai un **izlasi izvadi**, pirms turpini.

Vārdnīca: *image* = Docker attēls, *container* = konteineris, *repository* =
repozitorijs, *branch* = zars, *commit* = komits, *pipeline* = CI/CD konveijers,
*deploy* = izvietošana serverī, *rollback* = atgriešana uz iepriekšējo versiju.

---

## A daļa: Datora sagatavošana

### 0. uzdevums: Pārbaudi savu datoru

🎯 Pārliecinies, ka tavs dators var darbināt laboratoriju.

🛠 Soļi
1. Atver **Task Manager → Performance**.
   - **Memory**: pieraksti RAM apjomu. Minimums ir 8 GB, ērti strādāt var ar 16 GB.
   - **CPU**: laukā *Virtualization* jābūt **Enabled**. Ja tur ir *Disabled*,
     ieslēdz to BIOS/UEFI iestatījumos (meklē *Intel VT-x*, *AMD-V* vai *SVM*).
2. Atver **File Explorer → This PC** un apskati, cik brīvas vietas ir diskā **C:**.
   Vajag **vismaz 20 GB brīvas vietas**.
3. Nospied `Win + R`, ieraksti `winver` un nospied Enter. Vajag Windows 11 (vai Windows 10 22H2).

✅ Pārbaude: virtualizācija ir ieslēgta, RAM ≥ 8 GB, un C: diskā ir ≥ 20 GB brīvas vietas.

⚡ Bieža kļūda: virtualizācija ir izslēgta, bet to pamana tikai 3. uzdevumā,
kad Docker nestartē. Pārbaudi to tagad.

❓ Jautājumi
1. Kāpēc Docker uz Windows vajadzīga aparatūras virtualizācija?
2. WSL glabā Linux failus vienā lielā virtuālā diska failā uz C:. Kas notiek
   ar šo failu, kad tu lejupielādē 2 GB lielu Docker attēlu?

---

### 1. uzdevums: Instalē WSL2 un Ubuntu

🎯 Palaid īstu Linux sistēmu Windows iekšienē.

🛠 Soļi
1. Atver **PowerShell kā administrators** un izpildi:
   ```powershell
   PS> wsl --install -d Ubuntu
   ```
2. **Pārstartē** datoru, kad tas tiek prasīts.
3. Pēc pārstartēšanas Ubuntu atvērsies pats. Izvēlies **lietotājvārdu** (mazajiem
   burtiem, bez atstarpēm) un **paroli**. Šī parole būs vajadzīga komandai `sudo`.
4. Atver PowerShell vēlreiz (administratora tiesības vairs nav vajadzīgas):
   ```powershell
   PS> wsl -l -v
   ```

✅ Pārbaude: sarakstā ir `Ubuntu` ar **VERSION 2**.

⚡ Bieža kļūda: sarakstā ir `VERSION 1`. Pārslēdz uz WSL2:
`PS> wsl --set-version Ubuntu 2`.

❓ Jautājumi
1. Kāda ir atšķirība starp WSL1 un WSL2?
2. Ubuntu terminālī izpildi `uname -a`. Kāds kodols (kernel) darbojas?

---

### 2. uzdevums: Piešķir WSL pietiekami daudz atmiņas

🎯 Nosaki, cik daudz RAM un swap drīkst izmantot WSL.

🛠 Soļi
1. Windows vidē atver Notepad un izveido failu `C:\Users\<tavs-windows-lietotājs>\.wslconfig`.
   Pārliecinies, ka tas netiek saglabāts kā `.wslconfig.txt`.
   ```ini
   [wsl2]
   memory=6GB      # apmēram puse līdz divas trešdaļas no RAM (ja tev ir 8 GB, liec 4GB)
   swap=4GB
   ```
2. Pārstartē WSL:
   ```powershell
   PS> wsl --shutdown
   ```
3. Atver Ubuntu vēlreiz un izpildi:
   ```bash
   $ free -h
   $ nproc
   ```

✅ Pārbaude: `free -h` rāda kopējo atmiņu, kas ir tuvu tavam iestatījumam.

❓ Jautājums: kas notiek ar Windows, ja WSL drīkst izmantot *visu* RAM?

---

### 3. uzdevums: Instalē Docker Desktop

🎯 Instalē Docker un savieno to ar Ubuntu.

🛠 Soļi
1. Lejupielādē un instalē **Docker Desktop for Windows** no docker.com.
   Instalēšanas laikā atstāj atzīmētu **"Use WSL 2 instead of Hyper-V"**.
2. Palaid Docker Desktop un atver **Settings**:
   - **General**: jābūt atzīmētam *Use the WSL 2 based engine*.
   - **Resources → WSL integration**: ieslēdz **Ubuntu**, tad spied *Apply & restart*.
   - (Pēc izvēles) **Resources → Advanced → Disk image location**: ja tev ir
     cits disks ar vairāk brīvas vietas, pārvieto Docker disku uz to.
3. Ubuntu terminālī:
   ```bash
   $ docker version
   $ docker compose version
   $ docker run --rm hello-world
   ```

✅ Pārbaude: `hello-world` izdrukā *"Hello from Docker!"*.

⚡ Bieža kļūda: `docker version` parāda Client, bet Server vietā kļūdu. Docker
Desktop nav palaists, vai nav ieslēgta WSL integrācija (2. solis).

⚡ Bieža kļūda: `permission denied while trying to connect to the docker API at
unix:///var/run/docker.sock`. Tavs lietotājs nav grupā `docker` (pārbaudi ar
`$ id`). Pievieno to:
```bash
$ sudo usermod -aG docker $USER
```
Tad pārstartē WSL (`PS> wsl --shutdown`) un atver Ubuntu no jauna. Jaunā grupa
darbojas tikai jaunās sesijās, tāpēc nepietiek tikai aizvērt termināli. Pārbaude:
`$ id` rāda `docker`, un `$ docker version` rāda arī **Server**.

❓ Jautājumi
1. `docker version` rāda **Client** un **Server**. Kur darbojas katrs no tiem?
2. Izlasi tekstu, ko izdrukā `hello-world`. Uzskaiti 4 soļus, ko izpildīja Docker.

---

### 4. uzdevums: Sagatavo Linux rīkus

🎯 Instalē laboratorijai vajadzīgos rīkus un iestati Git un VS Code.

🛠 Soļi
1. Ubuntu terminālī:
   ```bash
   $ sudo apt update && sudo apt install -y make git python3 openssh-client curl
   $ git config --global user.name  "Tavs Vārds"
   $ git config --global user.email "tu@example.com"
   $ git config --global init.defaultBranch main
   ```
2. Instalē **VS Code** uz Windows un pievieno paplašinājumu **WSL** (no Microsoft).
3. Izveido projektu mapi **Linux failu sistēmā** un atver to VS Code:
   ```bash
   $ mkdir -p ~/projects && cd ~/projects
   $ code .
   ```
   VS Code apakšējā kreisajā stūrī jābūt redzamam **WSL: Ubuntu**.

✅ Pārbaude: `make --version`, `git --version` un `python3 --version` strādā,
un VS Code ir pieslēgts WSL.

⚡ Bieža kļūda: VS Code atver mapi Windows pusē. Ja apakšējā kreisajā stūrī nav
**WSL: Ubuntu**, aizver logu un palaid `code .` no Ubuntu termināļa.

❓ Jautājums: kāpēc kodam jāatrodas mapē `~/projects`, nevis
`/mnt/c/Users/...`? (Mājiens: ātrums un failu tiesības.)

---

## B daļa: Docker pamati

### 5. uzdevums: Tavi pirmie konteineri

🎯 Apgūsti ikdienas Docker komandas.

🛠 Soļi
```bash
$ docker run -d --name web -p 8081:80 nginx      # palaid tīmekļa serveri fonā
$ docker ps                                       # kas šobrīd darbojas?
```
Atver http://localhost:8081 savā Windows pārlūkā.

```bash
$ docker logs web                                 # tikko veiktie pieprasījumi
$ docker exec -it web bash                        # čaula konteinera IEKŠIENĒ
#   cat /etc/os-release ; ls /usr/share/nginx/html ; exit
$ docker stop web && docker rm web
$ docker images                                   # attēli tavā diskā
$ docker system df                                # cik vietas aizņem Docker
```

Tagad izmēģini **sējumu** (volume), t.i., datus, kas paliek arī pēc konteinera dzēšanas:
```bash
$ mkdir -p ~/projects/hello && echo '<h1>Sveiki no WSL</h1>' > ~/projects/hello/index.html
$ docker run -d --name web -p 8081:80 -v ~/projects/hello:/usr/share/nginx/html:ro nginx
```
Atsvaidzini lapu. Izmaini `index.html` un atsvaidzini vēlreiz. Kad esi pabeidzis:
`docker rm -f web`.

✅ Pārbaude: tu redzēji savu HTML lapu, ko pasniedz konteineris.

⚡ Bieža kļūda: `-p 8081:80` uzraksta otrādi. Kreisais skaitlis ir tavs dators,
labais ir konteiners.

⚡ Bieža kļūda: ar sējumu joprojām redzi *"Welcome to nginx!"*, un arī
`$ docker exec web cat /usr/share/nginx/html/index.html` izdrukā nginx noklusējuma
lapu. Tas nozīmē, ka tava mape konteinerā nav piemontēta. Ja ceļš pirms `:` nav
absolūts esošs ceļš (piemēram, `~` netika izvērsts vai ceļā ir drukas kļūda),
Docker var izveidot **nosauktu sējumu** (named volume), aizpildīt to ar attēla
failiem un izmantot to atkārtoti. Tāpēc nepalīdz arī cits konteinera nosaukums vai
ports. Pārbaudi:
```bash
$ docker inspect web --format '{{json .Mounts}}'   # jābūt "Type":"bind" un tavai mapei
```
Risinājums: palaid no mapes iekšienes ar absolūtu ceļu `$PWD`:
```bash
$ cd ~/projects/hello
$ docker rm -f web
$ docker run -d --name web -p 8081:80 -v "$PWD":/usr/share/nginx/html:ro nginx
```
Lieko sējumu atrodi ar `$ docker volume ls` un izdzēs ar `$ docker volume rm <nosaukums>`.

🔬 Padziļināti: pirms izpildi `docker run --rm -it ubuntu bash` un pēc tam `exit`,
paredzi, vai `docker ps -a` vēl rādīs šo konteineru. Kāpēc?

❓ Jautājumi
1. Kāda ir atšķirība starp **attēlu** (image) un **konteineri** (container)?
2. Ko nozīmē `-p 8081:80`? Kurš skaitlis attiecas uz tavu datoru?
3. Kas notiek ar failiem, kas ierakstīti konteinera iekšienē, kad tu izpildi `docker rm`?

---

## C daļa: DevOps laboratorija

### 6A. uzdevums: Uzbūvē laboratoriju ar rokām

🎯 Soli pa solim izveido savu Git serveri, CI izpildītāju (runner), attēlu
reģistru un serveri. Katrā solī saproti, **ko** tu izveido un **kāpēc** tas vajadzīgs.

Šis ir garākais uzdevums (apmēram 60 minūtes). Pēc katra soļa ir 🔎 pārbaude.
Neej tālāk, kamēr pārbaude neizdodas.

#### 6A.1. Lejupielādē laboratoriju un apskaties, kas tajā ir

```bash
$ cd ~/projects
$ git clone https://github.com/zirodev23/devops-laravel-lab.git
$ cd devops-laravel-lab/lab
$ code compose.yaml
```

> 💡 Visas `$` komandas šajā uzdevumā izpildi mapē `~/projects/devops-laravel-lab/lab`,
> ja vien nav norādīts citādi.

Izlasi `compose.yaml`. Tajā ir aprakstīti četri servisi: `gitea`, `runner`,
`registry` un `vps`. Piektais, `ci-image`, nav serviss: tas tikai uzbūvē attēlu,
kurā vēlāk darbosies CI uzdevumi.

🔎 Pieraksti piezīmēs katru servisu un vienu teikumu par to, ko tas dara.

#### 6A.2. Izveido noslēpumus (secrets)

Sistēmai vajag trīs noslēpumus. Tie glabāsies mapē `.secrets`, kuru Git ignorē
(apskati `lab/.gitignore`).

```bash
$ mkdir -p .secrets && chmod 700 .secrets
```

1. **SSH atslēgu pāris**, ar kuru CI pieslēgsies serverim:
   ```bash
   $ ssh-keygen -t ed25519 -N '' -C deploy@lab -f .secrets/deploy_key
   ```
   Tas izveido divus failus: `deploy_key` (privātā atslēga, slepena) un
   `deploy_key.pub` (publiskā atslēga, to drīkst rādīt).
2. **Laravel lietotnes atslēga** (`APP_KEY`), ar kuru lietotne šifrē sesijas un sīkdatnes:
   ```bash
   $ echo "base64:$(head -c 32 /dev/urandom | base64)" > .secrets/app_key
   ```
3. **Datubāzes parole** serverim:
   ```bash
   $ head -c 18 /dev/urandom | base64 | tr -d '/+=' > .secrets/db_password
   ```

🔎 `ls -la .secrets` rāda četrus failus. Atver `deploy_key.pub` un `deploy_key`
un salīdzini, kā tie izskatās.

> ⚠️ Šis solis jāizdara **pirms** servera palaišanas. Serveris sāknēšanas laikā
> nolasa `deploy_key.pub`. Ja faila vēl nav, Docker tā vietā izveido tukšu mapi,
> un pieslēgšanās ar atslēgu nestrādās.

#### 6A.3. Uzbūvē laboratorijas attēlus

Divi attēli netiek lejupielādēti gatavi, tie jāuzbūvē: serveris (`vps/Dockerfile`)
un CI uzdevumu vide (`ci-image/Dockerfile`). Kamēr notiek būvēšana, izlasi abus failus.

```bash
$ docker compose --profile build build
```

Pirmo reizi tas aizņem dažas minūtes. Ja internets ir lēns, izdari šo soli iepriekš.

🔎 `docker images | grep lab-` rāda `lab-vps` un `lab-ci`.

#### 6A.4. Palaid Gitea, reģistru un serveri

Vispirms pārliecinies, ka porti `3000`, `5000`, `2222` un `8080` ir brīvi:
`docker ps` nedrīkst rādīt citus konteinerus, kas tos izmanto.

🔬 Padziļināti: Gitea ir tikai konteiners. Izmēģini to bez laboratorijas:

```bash
$ docker run -d --name mini-gitea -p 3001:3000 gitea/gitea:latest
```

Atver http://localhost:3001: tur ir instalēšanas vednis. Tad notīri:

```bash
$ docker logs mini-gitea | tail -20
$ docker rm -f mini-gitea
```

Laboratorijā ir tas pats konteiners, tikai ar gatavu konfigurāciju failā
`lab/compose.yaml`, tāpēc vedņa nav.

Runner vēl nepalaid, jo tam vajag atslēgu no Gitea (6A.6. solis).

```bash
$ docker compose up -d --wait gitea registry vps
$ docker compose ps
```

🔎 Pārbaudi katru servisu atsevišķi:
- **Gitea**: atver http://localhost:3000. Lapa atveras, bet pieslēgties vēl nav ar ko.
- **Reģistrs**: `curl http://localhost:5000/v2/_catalog` atbild `{"repositories":[]}`.
  Tas ir tukšs, jo tajā vēl nav neviena attēla.
- **Serveris**: pieslēdzies ar savu jauno atslēgu un tūlīt izej:
  ```bash
  $ ssh -i .secrets/deploy_key -p 2222 deploy@localhost
  deploy@vps:~$ exit
  ```
  Pirmajā reizē SSH pajautās, vai uzticēties serverim. Atbildi `yes`.

#### 6A.5. Izveido savu Gitea lietotāju

Gitea reģistrācija ir izslēgta (`DISABLE_REGISTRATION` failā `compose.yaml`),
tāpat kā uzņēmuma serverī. Tāpēc pirmo lietotāju izveido administrators ar
komandu servera iekšienē:

```bash
$ docker compose exec -u git gitea gitea admin user create --admin \
    --username student --password student123 \
    --email student@lab.local --must-change-password=false
```

🔎 Pieslēdzies http://localhost:3000 kā `student` / `student123`.

#### 6A.6. Pieslēdz CI izpildītāju (runner)

Gitea pati CI uzdevumus neizpilda. To dara atsevišķa programma, *runner*.
Runner reģistrējas Gitea ar vienreizēju atslēgu (token).

1. Gitea atver **Site Administration → Actions → Runners → Create new Runner**
   un nokopē atslēgu.
2. Saglabā to failā `lab/.env`. Docker Compose šo failu nolasa automātiski
   (apskati `RUNNER_TOKEN` failā `compose.yaml`):
   ```bash
   $ echo "RUNNER_TOKEN=ielīmē-šeit-savu-atslēgu" > .env
   ```
3. Palaid runner un izlasi tā žurnālu:
   ```bash
   $ docker compose up -d runner
   $ docker compose logs runner
   ```
   Kad žurnālā redzi, ka reģistrācija izdevusies, nospied `Ctrl+C`.

🔎 Atsvaidzini lapu **Site Administration → Actions → Runners**: `lab-runner`
ir **Idle** (tiešsaistē, gaida darbu).

Atver `runner/config.yaml` un atrodi rindu ar `ubuntu-latest`. Tā nosaka, ka
katrs CI uzdevums ar `runs-on: ubuntu-latest` darbosies attēlā `lab-ci`, ko tu
uzbūvēji 6A.3. solī.

#### 6A.7. Izveido repozitoriju

Gitea nospied **+ → New Repository**:
- **Repository Name**: `devops-laravel-app`
- **Default Branch**: `main`
- Lauku **Initialize Repository** atstāj **neatzīmētu**. Saturu tu nosūtīsi pats 6A.9. solī.

🔎 Repozitorija lapa rāda tukša repozitorija norādījumus (*"Clone this repository"*).

#### 6A.8. Pievieno konveijera noslēpumus un mainīgos

CI un Deploy uzdevumiem vajag zināt, kur ir reģistrs un serveris, un vajag
atslēgas, lai tiem piekļūtu. Repozitorijā atver **Settings → Actions**.

**Secrets** (vērtība pēc saglabāšanas vairs nav redzama):

| Nosaukums | Vērtība | Kā to iegūt |
|---|---|---|
| `VPS_SSH_KEY` | privātā atslēga | `cat .secrets/deploy_key`. Kopē **visu**, ieskaitot rindas `-----BEGIN` un `-----END` |
| `APP_KEY` | lietotnes atslēga | `cat .secrets/app_key` |
| `DB_PASSWORD` | datubāzes parole | `cat .secrets/db_password` |

**Variables** (vērtība ir redzama visiem):

| Nosaukums | Vērtība | Ko tas nozīmē |
|---|---|---|
| `REGISTRY` | `localhost:5000` | reģistra adrese, ko redz CI uzdevumi |
| `VPS_REGISTRY` | `registry:5000` | tā paša reģistra adrese, ko redz serveris |
| `VPS_HOST` | `localhost` | servera adrese |
| `VPS_PORT` | `2222` | servera SSH ports |
| `VPS_USER` | `deploy` | lietotājs serverī |
| `APP_URL` | `http://localhost:8080` | lietotnes adrese serverī |

🔎 Atver `app/.gitea/workflows/deploy.yml` (mapē `~/projects/devops-laravel-lab`)
un atrodi katru nosaukumu kā `secrets.XXX` vai `vars.XXX`. Visiem deviņiem jābūt
gan failā, gan Gitea.

#### 6A.9. Izveido savu lietotnes kopiju un nosūti to uz Gitea

Mapē `app/` ir Laravel lietotnes sagatave. Nokopē to kā savu projektu un izveido
tam jaunu Git vēsturi:

```bash
$ cp -r ~/projects/devops-laravel-lab/app ~/projects/devops-laravel-app
$ cd ~/projects/devops-laravel-app
$ git init -b main
$ git add -A
$ git commit -m "Initial Laravel app"
$ git remote add origin http://localhost:3000/student/devops-laravel-app.git
$ git push -u origin main          # lietotājs: student, parole: student123
```

🔎 Gitea atsvaidzini repozitorija lapu: faili ir redzami. Atver **Actions**: ir
sākusies pirmā **CI** palaišana. To sāka tavs `git push`.

✅ Pārbaude: `docker compose ps` (mapē `lab`) rāda **gitea**, **runner**,
**registry** un **vps** kā *running*, un tavā repozitorijā ir sākusies CI palaišana.

Tev jāprot parādīt katru daļu, ko izveidoji:

| Ko izveidoji | Kā to pārbaudīt (mapē `lab`) |
|---|---|
| Gitea lietotājs `student` | `docker compose exec -T -u git gitea gitea admin user list` |
| Repozitorijs `student/devops-laravel-app` | http://localhost:3000/student/devops-laravel-app |
| Runner, reģistrēts ar atslēgu | http://localhost:3000/-/admin/actions/runners |
| 3 noslēpumi un 6 mainīgie | Gitea → Settings → Actions → Secrets / Variables |
| 3 noslēpumi mapē `lab/.secrets/` | `ls -l .secrets/` (failiem tiesības `600`, mapei `700`) |
| Darba kopija | `git -C ~/projects/devops-laravel-app log --oneline` |

> 🆘 **Iestrēgi?** Komanda `make setup` (mapē `lab`) izdara visus šos soļus
> automātiski un izlaiž tos, kas jau ir izdarīti. To tu sīkāk izpētīsi 6B uzdevumā.

❓ Jautājumi
1. Kāpēc noslēpumi glabājas mapē `.secrets` un Gitea, bet ne Git repozitorijā?
2. Serveris saņēma **publisko** atslēgu, bet Gitea **privāto**. Kāpēc ne otrādi?
3. Runner piemontē `/var/run/docker.sock`. Ko tas ļauj darīt CI uzdevumam?
4. Kāpēc reģistram ir divas adreses (`localhost:5000` un `registry:5000`)?
5. Gitea rāda noslēpumu nosaukumus, bet ne vērtības. Kurš fails tavā diskā zina
   `APP_KEY` vērtību?

---

### 6B. uzdevums: Automatizē to, ko izdarīji ar rokām

🎯 Pārvērt 6A uzdevuma soļus skriptā, ko var palaist atkārtoti.

6A uzdevumā tu izpildīji deviņus soļus, ievadīji vairākas atslēgas un daudz klikšķināji.
Iedomājies, ka tas jādara katram jaunam kolēģim vai katru reizi, kad
laboratorija salūzt. Tieši šim nolūkam DevOps inženieri raksta skriptus.

🛠 Soļi
1. Uzraksti savā piezīmju failā, kurus 6A soļus tu varētu automatizēt un kuri
   tev šķiet grūti automatizējami. Piemēram, kā skripts varētu iegūt runner
   atslēgu bez klikšķināšanas Gitea?
2. Atver `lab/bin/setup.sh`. Katru `==>` soli savieno ar atbilstošo 6A soli.
   Atrodi, kā skripts atrisināja tos soļus, kurus tu atzīmēji kā grūtus:
   - runner atslēga: `gitea actions generate-runner-token`;
   - repozitorijs, noslēpumi un mainīgie: Gitea API (`curl .../api/v1/...`).
3. Izdzēs savu laboratoriju un uzbūvē to vēlreiz ar vienu komandu:
   ```bash
   $ cd ~/projects/devops-laravel-lab/lab
   $ make reset          # izdzēš Gitea, reģistru, serveri, .secrets un .env
   $ make setup
   ```
   Tavs kods mapē `~/projects/devops-laravel-app` paliek. Skripts to atkal nosūta uz Gitea.
4. Palaid `make setup` **otrreiz** un salīdzini izvadi ar pirmo reizi.

✅ Pārbaude: `make status` rāda **gitea**, **runner**, **registry** un **vps** kā
*running*, Gitea ir sākusies jauna CI palaišana, un tu vari katram `==>` solim
nosaukt tā 6A soli.

⚡ Bieža kļūda: palaist `make setup` vēlreiz, cerot, ka tas kaut ko salabos. Skripts
izlaiž visu, kas jau eksistē, tāpēc salauztu soli tas neatkārtos. Lai sāktu no
nulles, izmanto `make reset`.

❓ Jautājumi
1. Kā skripts zina, ka lietotājs, repozitorijs vai atslēga jau eksistē? Kāpēc
   ir svarīgi, ka skriptu var droši palaist vairākas reizes?
2. Kuru 6A soli skripts izdara citādi, nekā to darīji tu? Kāpēc?
3. Kas būtu jāmaina skriptā, lai tas izveidotu laboratoriju lietotājam `anna`,
   nevis `student`? (Apskati skripta sākumu.)
4. (Pēc izvēles) Uzraksti savu `my-setup.sh`, kas automatizē 6A.2.–6A.4. soli,
   un pārbaudi, ka to var palaist divreiz pēc kārtas bez kļūdām.

---

### 7. uzdevums: Ekskursija pa laboratoriju

🎯 Izseko pirmajai CI palaišanai un atrodi tās rezultātu reģistrā.

🛠 Soļi
1. Gitea repozitorijā **devops-laravel-app** atver **Actions** un atver CI palaišanu,
   ko sāka tavs `git push`. Izlasi katra uzdevuma (job) žurnālu.
2. Kamēr tā darbojas, izpildi `docker ps`. Uzdevumi darbojas kā atsevišķi
   konteineri līdzās laboratorijai. Kā tos atpazīt?
3. Atver **Settings → Actions → Secrets**. Vai vari izlasīt kāda noslēpuma vērtību,
   ko pats ievadīji?
4. Kad CI ir pabeigts, atver reģistru: http://localhost:5000/v2/_catalog

✅ Pārbaude: pirmā CI palaišana ir **zaļa** (visi uzdevumi ✔), un reģistra
katalogā ir `student/devops-laravel-app`.

🔬 Padziļināti: `ci.yml` atļauj `lint`, `analyse` un `test` darbināt paralēli, bet
žurnālā tie notiek pēc kārtas. Iemesls ir `capacity: 1` failā
`lab/runner/config.yaml`. Nomaini to uz `3`, mapē `lab` izpildi
`docker compose up -d --force-recreate runner` un salīdzini, cik ilgi tagad ilgst CI.

❓ Jautājumi
1. Uzzīmē `ci.yml` uzdevumus kā kastītes ar bultām (`needs:`). Kuri uzdevumi
   var izpildīties paralēli?
2. Kāpēc uzdevums `publish` izpildās tikai zarā `main`?
3. Kāda ir atšķirība starp **noslēpumu** (secret) un **mainīgo** (variable)?

---

### 8. uzdevums: Lokālā izstrādes vide

🎯 Darbini lietotni savā datorā, lai koda izmaiņas uzreiz būtu redzamas.

> 💡 Maz RAM? Apstādini laboratoriju, kamēr strādā lokāli (`cd ~/projects/devops-laravel-lab/lab && make down`),
> un vēlāk palaid to atkal ar `make up`.

🛠 Soļi
```bash
$ cd ~/projects/devops-laravel-app
$ code .
$ make setup         # tikai pirmo reizi
$ make               # visu īsceļu saraksts
```
- Lietotne: http://localhost:8000
- Mailpit (notver e-pastus): http://localhost:8025

Atver `resources/views/welcome.blade.php`, izmaini kādu redzamu virsrakstu,
saglabā un atsvaidzini pārlūku.

```bash
$ make test
$ make lint
$ make stan
$ make shell         # čaula lietotnes konteinerī: izmēģini `php artisan about`, tad `exit`
```

✅ Pārbaude: tavas izmaiņas parādās pārlūkā bez pārbūvēšanas, un test, lint un
stan izpildās veiksmīgi.

❓ Jautājumi
1. Kāpēc izmaiņas ir redzamas uzreiz? (Apskati `volumes:` failā `compose.yaml`.)
2. Lietotne darbojas konteinerī. Kā tā atrod datubāzi pēc `DB_HOST: db`?

---

### 9. uzdevums: Dockerfile no iekšpuses (attēli, posmi, kešatmiņa)

🎯 Izproti daudzposmu būvēšanu (multi-stage build) un slāņu kešatmiņu.

🛠 Soļi
1. Izlasi `Dockerfile` no sākuma līdz beigām. Atrodi posmus: `base`, `dev`,
   `vendor`, `assets`, `ci`, `prod`.
2. Uzbūvē produkcijas attēlu un izpēti to:
   ```bash
   $ make prod-build
   $ docker images devops-laravel-app
   $ docker history devops-laravel-app:local
   ```
3. Uzreiz palaid būvēšanu **vēlreiz** un nomēri laiku: `time make prod-build`.
4. Izmaini vienu rindu failā `resources/views/welcome.blade.php` un būvē vēlreiz.
   Kuri soļi ir `CACHED`, un kuri tiek izpildīti no jauna?
5. Tagad pievieno tukšu rindu `composer.json` beigās, būvē vēlreiz un salīdzini.
   **Pēc tam atcel šīs izmaiņas** (`git checkout composer.json`).

✅ Pārbaude: tu vari izskaidrot, kāpēc otrā būvēšana bija daudz ātrāka par pirmo.

⚡ Bieža kļūda: aizmirst `git checkout composer.json`. Vēlāk CI krīt it kā bez
iemesla. Pirms darba beigām pārbaudi `git status`.

🔬 Padziļināti: `make prod-build` uzbūvē tikai vienu zaru no Dockerfile koka:

```
base ── dev      (lokālā izstrāde, kods kā sējums)
     ── vendor   (tikai produkcijas PHP pakotnes)
     ── ci       (kods + izstrādes pakotnes; te darbojas lint un testi)
     ── prod ─── paņem gatavo no vendor un assets
assets (node) ──┘
```

Pirms katras komandas pieraksti, cik MB tu sagaidi:

```bash
$ docker build --target base -t toy:base .
$ docker build --target ci   -t toy:ci .
$ docker build --target prod -t toy:prod .
$ docker images | grep toy
```

Kāpēc `prod` ir mazāks par `ci`, lai gan tajā ir vairāk lietu?

❓ Jautājumi
1. Kāpēc Dockerfile kopē `composer.json composer.lock` **pirms** `COPY . .`?
2. `prod` attēlā nav Node.js, bet tajā ir nokompilēti CSS un JS faili. Kā tā?
3. Kāpēc produkcijas konteineris darbojas kā `www-data`, nevis kā `root`?
4. Salīdzini `devops-laravel-app:local` (prod) un `app-ci:local` izmērus (ja palaidi
   `make ci`). Kāpēc tie atšķiras?

---

### 10. uzdevums: Docker Compose: salauz un salabo

🎯 Izproti servisus, tīklus, vides mainīgos un sējumus.

🛠 Soļi
1. Failā `compose.yaml` nomaini `DB_HOST: db` uz `DB_HOST: database`.
2. Pielieto izmaiņas: `make up`. Atver http://localhost:8000. Kādu kļūdu tu redzi?
3. Izmeklē problēmu kā inženieris:
   ```bash
   $ docker compose ps
   $ docker compose logs app --tail 50
   $ docker compose exec app getent hosts db
   $ docker compose exec app getent hosts database
   ```
4. Atgriez vērtību `db` un izpildi `make up`.
5. Ieskaties datubāzē:
   ```bash
   $ docker compose exec db psql -U laravel -c '\dt'
   ```
6. Eksperiments ar sējumiem:
   - `make down`, tad `make up`. Vai tabulas joprojām ir?
   - `docker compose down -v`, tad `make setup`. Kas notika ar datiem?

✅ Pārbaude: tu salauzi lietotni, atradi cēloni žurnālos un to salaboji.

❓ Jautājumi
1. Kāpēc `db` tiek pārvērsts IP adresē, bet `database` netiek?
2. Kāda ir atšķirība starp `docker compose down` un `docker compose down -v`?

---

### 11. uzdevums: Git darba plūsma: zars, push, pull request

🎯 Strādā kā komanda: nekad nesūti izmaiņas tieši uz `main`.

🛠 Soļi
1. Ļauj Git atcerēties tavu Gitea paroli (laboratorijā tas ir pieļaujami, **īstā darbā nē**):
   ```bash
   $ git config --global credential.helper store
   ```
2. Izveido zaru, veic izmaiņas un nosūti tās:
   ```bash
   $ cd ~/projects/devops-laravel-app
   $ git switch -c feature/my-heading
   # izmaini resources/views/welcome.blade.php
   $ git add -A && git commit -m "Change welcome heading"
   $ git push -u origin feature/my-heading      # lietotājs: student / parole: student123
   ```
3. Gitea atver **Pull Requests → New Pull Request**: apvieno `feature/my-heading` ar `main`.
4. Vēro, kā sākas **CI** tavam pull request. Pagaidi, līdz tas kļūst zaļš.
5. Gitea **apvieno (Merge)** pull request. Tad atjauno savu lokālo kopiju:
   ```bash
   $ git switch main && git pull
   ```
6. Atver **Actions** vēlreiz: zarā `main` ir sākusies jauna CI palaišana.

✅ Pārbaude: tavas izmaiņas ir zarā `main`, un tu redzēji CI izpildāmies **divreiz**
(vienreiz PR, vienreiz `main`).

❓ Jautājumi
1. Tikai zara nosūtīšana CI nepalaida, bet PR atvēršana palaida. Kāpēc?
   (Apskati `ci.yml` sadaļu `on:`.)
2. Kurš uzdevums PR palaišanā tika **izlaists** (skipped), bet zarā `main` izpildījās?

---

### 12. uzdevums: Salauz konveijeru (ar nolūku)

🎯 Redzi, kā katrs kvalitātes vārts noķer citu kļūdas veidu.

Katru daļu dari **savā zarā** un atver tai PR. Katrai daļai:
1. Vispirms palaid atbilstošo lokālo komandu un redzi, kā tā neizdodas.
2. Nosūti izmaiņas un atver PR, tad vēro, kā CI krīt. Izlasi žurnālu un atrodi precīzo rindu.
3. Salabo, nosūti vēlreiz un vēro, kā CI kļūst zaļš.

**12a: Koda stils (Pint)**. Failā `routes/web.php` nomaini `view('welcome')` uz
`view("welcome")`. Lokāli: `make lint`. Salabo automātiski ar `make fix`.

**12b: Krītošs tests**. Failā `tests/Feature/ExampleTest.php` aiz
`assertStatus(200)` pievieno šo rindu:
```php
$response->assertSee('DevOps rocks');
```
Lokāli: `make test`. Panāc, lai tests izdodas, pievienojot šo tekstu sākumlapai.

**12c: Tipu kļūda (Larastan)**. Failā `app/Models/User.php` pievieno šo metodi:
```php
public function displayName(): int
{
    return 'Name: '.$this->name;
}
```
Lokāli: `make stan`. Izlabo atgriežamo tipu, lai tas būtu pareizs.

**12d: Palaid visu konveijeru lokāli**: `make ci`

✅ Pārbaude: katrai no trim kļūdām tu Gitea redzēji sarkanu ❌ uzdevumu,
un pēc labojuma zaļu ✔.

❓ Jautājumi
1. Kurš CI uzdevums krita 12a, 12b un 12c gadījumā?
2. Kāpēc ir noderīgi, ka `make ci` izmanto **to pašu attēlu**, ko konveijers?
3. Vai labāk šīs kļūdas atrast lokāli vai CI? Kāpēc vajag abus?

---

### 13. uzdevums: Artefakti un reģistrs

🎯 Izproti, ko CI izveido: versijētu Docker attēlu.

🛠 Soļi
1. Pēc zaļas CI palaišanas zarā `main` atver http://localhost:5000/v2/_catalog
2. Apskati sava attēla birkas (tags):
   ```bash
   $ curl -s http://localhost:5000/v2/student/devops-laravel-app/tags/list
   ```
3. Salīdzini birkas ar saviem komitiem:
   ```bash
   $ git log --format='%H %s' -5
   ```

✅ Pārbaude: katram zaļam komitam zarā `main` ir attēla birka, kas **sakrīt ar
pilno komita SHA**.

❓ Jautājumi
1. Kāpēc attēlus marķējam ar komita SHA, nevis tikai ar `latest`?
2. Ja CI krīt kādam komitam, vai šis komits saņem attēlu? Kāpēc tas ir svarīgi?

---

### 14. uzdevums: Serveris (VPS)

🎯 Izpēti Linux serveri tā, kā to darītu administrators.

🛠 Soļi
```bash
$ cd ~/projects/devops-laravel-lab/lab
$ make vps                 # SSH pieslēgšanās kā lietotājam "deploy"
```
Serverī:
```bash
whoami; id; hostname
cat ~/.ssh/authorized_keys
sudo sshd -T | grep -Ei 'passwordauthentication|permitrootlogin'
docker ps
df -h
sudo ufw status
exit
```
Tagad mēģini pieslēgties **bez** atslēgas (tam jāneizdodas):
```bash
$ ssh -p 2222 -o PubkeyAuthentication=no deploy@localhost
```

✅ Pārbaude: tu vari pieslēgties ar atslēgu, bet pieslēgšanās ar paroli tiek atteikta.

> ⚠️ Laboratorijas VPS neizpildi `ufw enable`. **Īstā** serverī vispirms
> atļauj portu 22 (`ufw allow OpenSSH`) un tikai *tad* ieslēdz ugunsmūri,
> citādi tu pats sev aizslēgsi piekļuvi.

❓ Jautājumi
1. Kāpēc SSH atslēgas ir drošākas par parolēm?
2. Kāpēc `PermitRootLogin no` ir laba ideja?
3. Atrašanās grupā `docker` ir gandrīz tas pats, kas būt root. Kāpēc?

---

### 15. uzdevums: Tava pirmā izvietošana (deploy)

🎯 Izvieto lietotni serverī ar vienu klikšķi.

🔬 Padziļināti, pirms spied pogu: izvieto ar rokām (apmēram 20 minūtes). Tad tu
redzēsi, ka poga nedara maģiju, tā izpilda tos pašus `ssh` un `scp`.

1. Atrodi sava attēla pilno SHA:
   ```bash
   $ curl -s http://localhost:5000/v2/student/devops-laravel-app/tags/list
   ```
2. Nokopē compose failu uz serveri (tas pats, ko dara solis *Upload compose file*):
   ```bash
   $ cd ~/projects/devops-laravel-lab/lab
   $ ssh -i .secrets/deploy_key -p 2222 deploy@localhost 'mkdir -p ~/app'
   $ scp -i .secrets/deploy_key -P 2222 \
       ~/projects/devops-laravel-app/deploy/compose.prod.yaml deploy@localhost:~/app/compose.yaml
   ```
3. Gitea noslēpumus atpakaļ neatdod, tāpēc vērtības nolasi savā datorā:
   ```bash
   $ cat .secrets/app_key; echo; cat .secrets/db_password; echo
   ```
4. Serverī (`make vps`) uzraksti `.env` un palaid lietotni (solis *Write .env on the server*):
   ```bash
   cd ~/app
   umask 077
   cat > .env <<'EOF'
   IMAGE=registry:5000/student/devops-laravel-app:<pilns SHA>
   APP_KEY=<ielīmē no app_key>
   DB_PASSWORD=<ielīmē no db_password>
   APP_URL=http://localhost:8080
   EOF
   docker compose up -d --wait
   docker compose exec -T app php artisan migrate --force
   ```
5. Savā datorā: `curl -fsS http://localhost:8080/up && echo OK`.
6. Notīri, lai konveijers sāktu no tukša servera. Serverī:
   ```bash
   cd ~/app && docker compose down && cd && rm -rf ~/app
   exit
   ```

🛠 Soļi
1. Izlasi `.gitea/workflows/deploy.yml`. Katram solim uzraksti vienu teikumu par to, ko tas dara.
2. Gitea: **Actions → Deploy → Run workflow** (zars `main`, laukā *tag* neko neraksti).
3. Seko žurnālam soli pa solim.
4. Atver http://localhost:8080
5. Apskati rezultātu serverī:
   ```bash
   $ make vps
   cd ~/app && ls -la
   cat compose.yaml
   docker compose ps
   docker compose logs app --tail 20
   exit
   ```

✅ Pārbaude: lietotne strādā adresē http://localhost:8080, un solis **Smoke test** ir zaļš.

❓ Jautājumi
1. Failam `.env` serverī ir tiesības `600` (`umask 077`). Kāpēc?
2. Ko pārbauda solis **Smoke test**, un kāpēc tas ir pēdējais solis?
3. VPS lejupielādē attēlus no `registry:5000`, bet CI tos nosūta uz `localhost:5000`.
   Kāpēc vienam un tam pašam reģistram ir dažādi nosaukumi?
4. Kāpēc izvietošana ir **manuāla**, bet CI notiek automātiski?
5. Ja izvietoji ar rokām: kuri `deploy.yml` soļi tev nebija vajadzīgi?

---

### 16. uzdevums: Funkcija no sākuma līdz beigām

🎯 Izej visu ciklu pats: kods → tests → PR → CI → deploy.

🛠 Soļi
1. Jauns zars: `feature/hello`.
2. Failā `routes/web.php` pievieno:
   ```php
   Route::get('/hello', fn () => ['message' => 'Sveiki no <tavs vārds>']);
   ```
3. Pievieno testu failā `tests/Feature/HelloTest.php`:
   ```php
   <?php

   namespace Tests\Feature;

   use Tests\TestCase;

   class HelloTest extends TestCase
   {
       public function test_hello_returns_a_message(): void
       {
           $this->get('/hello')
               ->assertOk()
               ->assertJsonStructure(['message']);
       }
   }
   ```
4. Lokāli: http://localhost:8000/hello, tad `make test`, `make lint` un `make stan`.
5. Nosūti izmaiņas, atver PR, pagaidi, līdz tas ir zaļš, un apvieno (merge).
6. Pagaidi, līdz pabeidzas CI palaišana zarā `main` (tās uzdevums **publish**), tad palaid **Deploy**.
7. Pārbaudi: `curl http://localhost:8080/hello`

✅ Pārbaude: `/hello` strādā "serverī" portā 8080.

❓ Jautājums: uzskaiti visas vietas, kurām tavs kods izgāja cauri ceļā no
redaktora līdz VPS.

---

### 17. uzdevums: Datubāzes migrācija produkcijā

🎯 Droši maini datubāzes shēmu, izmantojot migrācijas.

🛠 Soļi
1. Jauns zars: `feature/notes-table`.
2. Izveido migrāciju:
   ```bash
   $ make shell
   php artisan make:migration create_notes_table
   exit
   ```
3. Rediģē jauno failu mapē `database/migrations/`, lai tabulai būtu `id`,
   kolonna `string('text')` un `timestamps()`.
4. Lokāli: `make migrate`, tad
   `docker compose exec db psql -U laravel -c '\dt'`.
5. PR → zaļš CI → merge → Deploy.
6. Pārbaudi serverī:
   ```bash
   $ make vps
   cd ~/app && docker compose exec db psql -U laravel -c '\dt'
   exit
   ```

✅ Pārbaude: tabula `notes` eksistē VPS datubāzē. To izveidoja izvietošanas
solis `migrate --force`.

❓ Jautājumi
1. Kāpēc migrācijas izpilda **izvietošanas laikā**, nevis attēla būvēšanas laikā?
2. Kāpēc produkcijā vajag `--force`?

---

### 18. uzdevums: Atgriešana (rollback)

🎯 Atcel neveiksmīgu laidienu mazāk nekā minūtē.

🛠 Soļi
1. Gitea atver zara `main` sadaļu **Commits** un nokopē **pilno SHA** (40 simboli)
   kādam komitam, kas bija **pirms** 16. uzdevuma.
2. **Actions → Deploy → Run workflow**, ielīmē SHA laukā **tag** un palaid.
3. `curl -i http://localhost:8080/hello`. Ko tu saņem tagad?
4. Atgriezies uz jaunāko versiju: palaid **Deploy** ar tukšu *tag* lauku.

✅ Pārbaude: tu pārslēdzi darbojošos serveri uz vecu versiju un atpakaļ.

⚡ Bieža kļūda: ielīmēt `latest` vai saīsinātu SHA. Vajag pilnu SHA (40 simboli).
Ja `docker compose pull` krīt, šim SHA nav attēla: pārbaudi, vai CI uzdevums
**publish** šim komitam izpildījās.

❓ Jautājumi
1. Kāpēc atgriešana bija tik ātra? (Būvēšana nenotika. Kāpēc?)
2. Tu atgriezi **kodu**, bet tabula `notes` no 17. uzdevuma joprojām ir
   datubāzē. Vai tā ir problēma? Kad tā varētu kļūt par problēmu?
3. Kas notiktu, ja tu ievadītu SHA, kam reģistrā nav attēla?

---

### 19. uzdevums (pēc izvēles): Izvietošana īstā VPS

🎯 Pierādi, ka tas pats konveijers strādā ar īstu serveri. Mainās tikai konfigurācija.

> 💶 Īsts VPS maksā naudu (Hetzner, DigitalOcean u.c. prasa dažus € mēnesī).
> **Izdzēs serveri**, kad esi pabeidzis.

🛠 Plāns
1. Izveido Ubuntu VPS un pievieno tam **publisko** atslēgu no `lab/.secrets/deploy_key.pub`.
2. Serverī: instalē Docker, izveido lietotāju `deploy` (grupā `docker`) un
   ieslēdz `ufw`, atļaujot portus 22 un 80.
3. Nosūti attēlu uz reģistru, kas serverim ir sasniedzams (Docker Hub vai GHCR),
   un pievieno konveijeram soli `docker login`.
4. Gitea **Settings → Actions → Variables** nomaini `VPS_HOST`, `VPS_PORT=22`,
   `APP_URL`, `REGISTRY` un `VPS_REGISTRY`.
5. Palaid **Deploy**.

❓ Jautājums: ko tu pievienotu, pirms sauktu šo risinājumu par "gatavu produkcijai"?
(Padomā par HTTPS, rezerves kopijām, uzraudzību un žurnāliem.)

---

### 20. uzdevums: Sakop un atbrīvo vietu diskā

🎯 Atstāj savu datoru kārtībā.

🛠 Soļi
```bash
$ docker system df                                  # kas aizņem vietu?
$ cd ~/projects/devops-laravel-app && make down
$ cd ~/projects/devops-laravel-lab/lab && make down # apstādina (dati saglabājas)
$ docker image prune -a                             # dzēš neizmantotos attēlus
$ docker builder prune                              # dzēš būvēšanas kešatmiņu
```
Lai izdzēstu **visu** no laboratorijas: `make reset` (mapē `lab/`).

WSL un Docker diska faili paši nesamazinās. Lai atdotu vietu atpakaļ Windows,
meklē "compact WSL vhdx".

✅ Pārbaude: `docker system df` rāda mazāk aizņemtas vietas nekā iepriekš.

---

## Papilduzdevumi

1. **Stingrāka analīze**: failā `phpstan.neon` paaugstini `level:` no 5 uz 8 un izlabo atrastās kļūdas.
2. **Aizsargā `main`**: Gitea **Settings → Branches** pievieno zaram `main` likumu,
   kas aizliedz tiešu push un pieprasa, lai CI pārbaudes būtu veiksmīgas.
3. **Jauns mainīgais**: padari `APP_NAME` konfigurējamu ar Gitea mainīgo
   (jāmaina gan `deploy.yml`, gan `deploy/compose.prod.yaml`).
4. **Automātiska izvietošana**: panāc, lai Deploy sākas automātiski pēc
   veiksmīga CI zarā `main`. Apspried ar kursabiedru: vai tā ir laba ideja?
5. **Pievieno servisu**: pievieno Redis failā `compose.yaml` un izmanto to kešatmiņai.

---

## Problēmu risināšana

| Problēma | Ko darīt |
|---|---|
| `Cannot connect to the Docker daemon` | Palaid Docker Desktop un pārbaudi **Settings → Resources → WSL integration → Ubuntu** |
| `port is already allocated` | Portu izmanto cits konteiners vai programma: `docker ps`, tad apstādini to |
| Viss ir ļoti lēns, būvēšana tiek pārtraukta | Nepietiek RAM: apstādini to vidi, ko neizmanto (`make down`), vai palielini `memory=` failā `.wslconfig` |
| `no space left on device` | `docker system df`, tad `docker image prune -a` un `docker builder prune` |
| `git push` katru reizi prasa paroli | `git config --global credential.helper store` |
| CI uzdevums paliek stāvoklī *waiting* | Pārbaudi, vai runner ir tiešsaistē: `cd lab && make logs s=runner` |
| Deploy krīt pie `docker compose pull` | Šim SHA attēls vēl nav izveidots: pagaidi CI uzdevumu **publish** vai izmanto pilno SHA |
| `localhost:3000` neatveras | `cd lab && make status`, tad `make up` |
| `lab-runner` nav tiešsaistē (6A.6. solis) | `cd lab && docker compose logs runner`. Ja atslēga ir nepareiza, izveido jaunu Gitea, ieraksti to `.env` un izpildi `docker compose up -d --force-recreate runner` |
| `ssh ... deploy@localhost` prasa paroli vai atsaka (6A.4. solis) | Serveris palaists pirms `deploy_key.pub` izveides. Pārbaudi ar `ls -la .secrets`: ja `deploy_key.pub` ir mape, izdzēs to (`rmdir .secrets/deploy_key.pub`), atkārto 6A.2. soli un izpildi `docker compose up -d --force-recreate vps` |
| `git push` atbild `repository not found` (6A.9. solis) | Pārbaudi, vai repozitorijs saucas tieši `devops-laravel-app` un pieder lietotājam `student` |
| Failu īpašnieks mapē `~/projects` ir root | Izpildi komandas caur `make` (tas nodod tavu UID) vai `sudo chown -R $USER: .` |

---

➡️ **Tālāk**: būvē savu Laravel lietotni soli pa solim: [02-laravel-app.md](02-laravel-app.md)
