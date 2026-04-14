# Fix: Teclado SDINNOVATION Mechanical Keyboard (PCYES ARKEUM) travando ao trocar RGB no Linux

**Dispositivo:** `36ae:feab` — SDINNOVATION Mechanical Keyboard  
**Sintoma:** trocar o modo de iluminação RGB via FN + tecla mais de uma vez faz o teclado travar completamente, parando de responder até ser reconectado manualmente.

---

## Diagnóstico

### Interfaces HID expostas

O teclado expõe 3 interfaces HID ao sistema:

| Interface | Função |
|-----------|--------|
| `1.0` | Teclado padrão |
| `1.1` | Multimídia / controles extras |
| `1.2` | **Interface proprietária** (RGB, macros, configuração) |

### Causa raiz

A interface `1.2` possui endpoints IN e OUT e é usada pelo firmware para controle proprietário (RGB, entre outros). Quando nenhum processo está lendo ativamente essa interface, o firmware entra em estado de travamento — provavelmente aguardando ACK ou drenagem do buffer.

O driver `hid-generic` do kernel não consome esses dados corretamente, o que faz o firmware travar após algumas trocas de modo RGB.

### Como a causa foi confirmada

Rodar o comando abaixo **enquanto o teclado estava em uso** impediu o travamento completamente:

```bash
sudo usbhid-dump -d 36ae:feab -i 2 -e stream > /dev/null
```

O `usbhid-dump` mantinha a interface 2 sendo lida ativamente via `libusb`, o que era suficiente para o firmware operar normalmente.

Posteriormente confirmado que manter um simples `cat /dev/hidraw<N>` lendo a interface proprietária tem o mesmo efeito.

---

## Solução

Criar um serviço systemd que mantém a interface proprietária sendo lida continuamente, detectando automaticamente o `hidraw` correto e lidando com desconexão/reconexão do teclado.

### Passo 1 — Script principal

Crie o arquivo `/usr/local/bin/sdinnovation-kbd-fix.sh`:

```bash
#!/bin/bash
VENDOR="36ae"
PRODUCT="feab"
TARGET_INPUT="input2"

find_hidraw() {
    for hidraw in /sys/class/hidraw/hidraw*/; do
        phys=$(cat "$hidraw/device/uevent" 2>/dev/null | grep HID_PHYS)
        vid_pid=$(cat "$hidraw/device/uevent" 2>/dev/null | grep HID_ID | grep -i "${VENDOR}.*${PRODUCT}")
        if [[ -n "$vid_pid" ]] && echo "$phys" | grep -q "$TARGET_INPUT"; then
            echo "/dev/$(basename "$hidraw")"
            return 0
        fi
    done
    return 1
}

READER_PID=""

while true; do
    HIDRAW=$(find_hidraw)

    if [[ -n "$HIDRAW" ]]; then
        if [[ -z "$READER_PID" ]] || ! kill -0 "$READER_PID" 2>/dev/null; then
            [[ -n "$READER_PID" ]] && kill "$READER_PID" 2>/dev/null
            cat "$HIDRAW" > /dev/null &
            READER_PID=$!
            echo "Reader iniciado com PID $READER_PID em $HIDRAW"
        fi
    else
        if [[ -n "$READER_PID" ]]; then
            kill "$READER_PID" 2>/dev/null
            READER_PID=""
            echo "Dispositivo desconectado, reader encerrado"
        fi
    fi

    sleep 2
done
```

Torne o script executável:

```bash
sudo chmod +x /usr/local/bin/sdinnovation-kbd-fix.sh
```

### Passo 2 — Unit systemd

Crie o arquivo `/etc/systemd/system/sdinnovation-kbd-fix.service`:

```ini
[Unit]
Description=SDINNOVATION Keyboard RGB fix
After=multi-user.target

[Service]
Type=simple
ExecStart=/usr/local/bin/sdinnovation-kbd-fix.sh
Restart=always
RestartSec=3

[Install]
WantedBy=multi-user.target
```

### Passo 3 — Ativar o serviço

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now sdinnovation-kbd-fix.service
```

### Verificar se está funcionando

```bash
systemctl status sdinnovation-kbd-fix.service
```

A saída esperada mostra um único processo `cat` rodando no CGroup do serviço, apontando para o `hidraw` da interface proprietária:

```
Active: active (running)
CGroup:
  ├─ /bin/bash /usr/local/bin/sdinnovation-kbd-fix.sh
  ├─ cat /dev/hidrawN
  └─ sleep 2
```

---

## Comportamento após o fix

- O serviço sobe automaticamente no boot
- Detecta o `hidraw` correto independente do número atribuído pelo kernel
- Se o teclado for desconectado e reconectado, o reader é encerrado e reiniciado automaticamente
- O RGB via FN + tecla funciona normalmente sem travar

---

## Notas técnicas

- O script identifica a interface correta via `HID_ID` (VID:PID) e `HID_PHYS` (sufixo `input2`) no sysfs, sem depender de número fixo de `hidraw`
- O serviço usa `Restart=always` para sobreviver a eventuais falhas
- Apenas a interface proprietária (`input2`) é monitorada; as interfaces de teclado e multimídia (`input0`, `input1`) continuam sendo gerenciadas normalmente pelo `hid-generic`
