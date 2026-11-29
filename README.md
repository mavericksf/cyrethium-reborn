<p align="center">
  <img src="config/includes.chroot/etc/calamares/branding/debian/logo.png" alt="Cyrethium Reborn" width="180">
</p>

# Cyrethium Reborn

> **Aviso:** Este é um **fork comunitário não oficial** e em estágio **beta**, criado para auditar, corrigir e modernizar o projeto descontinuado *Cyrethium GNU/Linux* (originalmente desenvolvido por `emk4sec`) sobre a base **Debian 13 (Trixie)**. Não há afiliação com o autor original.

## Sobre o Projeto
O **Cyrethium Reborn** reconstrói o ambiente do Cyrethium de forma totalmente reproduzível via **Debian `live-build` + Podman**, substituindo pacotes instalados fora do APT por pacotes `.deb` nativos, corrigindo falhas de OPSEC e atualizando a base para o Debian 13 (Trixie) com ambiente **MATE**.

### Principais melhorias nesta versão (`v0.1.0-beta1`)
- **Base atualizada:** Debian GNU/Linux 13 (Trixie, `amd64`), híbrida (BIOS + UEFI).
- **OPSEC (`balance-checker`):** blindado em modo *fail-closed* forçando 100% das conexões e DNS via Tor (`socks5h://127.0.0.1:9050`, `trust_env=False`).
- **Extensões atualizadas no build:** download automático das versões mais recentes do *uBlock Origin* e *NoScript* para os perfis do Firefox ESR.
- **Boot limpo:** zero serviços falhos na sessão Live (`systemctl --failed` zerado), com `tor@default`, `cyrethium-firstboot` e `permission-hardening` validados.
- **Identidade e instalador:** papéis de parede e ícones autorais restaurados, tela de boot dedicada (ISOLINUX/GRUB) e instalador **Calamares** configurado.

---

## Download e Verificação (Beta)

Baixe os arquivos da pré-release na aba **[Releases](https://github.com/mavericksf/cyrethium-reborn/releases)**:
1. `Cyrethium-Reborn-Trixie-amd64-*.iso`
2. `Cyrethium-Reborn-Trixie-amd64-*.iso.sha256`

Antes de iniciar ou gravar a imagem, verifique a integridade criptográfica na pasta onde salvou os dois arquivos:

```bash
sha256sum -c Cyrethium-Reborn-Trixie-amd64-*.iso.sha256
```

---

## Como Testar

Recomenda-se testar primeiro em máquina virtual (**QEMU/KVM**, **Virt-Manager** ou **VirtualBox**) com pelo menos **4 GB de RAM** e **25 GB de disco virtual** (caso queira testar o instalador Calamares):

```bash
qemu-system-x86_64 -enable-kvm -cpu host -machine q35 -m 4096 -smp 4 -cdrom Cyrethium-Reborn-Trixie-amd64-*.iso -boot d -vga virtio -display gtk
```

Para mídia física, grave em pendrive usando **Ventoy** ou `dd`.

### O que testar e reportar
Abra uma **[Issue](https://github.com/mavericksf/cyrethium-reborn/issues)** relatando:
- Comportamento do boot em BIOS Legacy e UEFI (informe marca/modelo do hardware ou hypervisor).
- Reconhecimento de rede (Wi-Fi/Ethernet), áudio e vídeo.
- Funcionamento do Tor, DNSCrypt, Firefox ESR e ferramentas do menu.
- Instalação completa via **Install Cyrethium Reborn** (Calamares).

---

## Como Compilar a Própria ISO

```bash
git clone [https://github.com/mavericksf/cyrethium-reborn.git](https://github.com/mavericksf/cyrethium-reborn.git)
cd cyrethium-reborn
./build_iso.sh
```

Requer `podman` instalado no host Linux.

## Créditos e Licença
Baseado nos scripts e conceitos originais do projeto *Cyrethium* (`emk4sec`, arquivado no SourceForge). As modificações, scripts de build e documentação deste fork são mantidos de forma aberta para auditoria e uso comunitário.
