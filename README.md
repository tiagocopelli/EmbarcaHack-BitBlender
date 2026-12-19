# BitBlender — Controle do Blender com a BitDogLab

Com o BitBlender, uso o joystick da BitDogLab para navegar na cena 3D e girar objetos no Blender. A placa envia os movimentos e o estado dos botões ao computador por Wi-Fi. Um dos botões também ativa o reconhecimento de voz para executar comandos como “cubo”, “esfera” e “renderizar”.

## Apresentação no EmbarcaHack

![Tiago Lauriano Copelli apresentando o BitBlender com a BitDogLab e o Blender](imagens/embarcahack-2025.webp)

Apresentei o **BitBlender no 1º EmbarcaHack**, hackathon do programa EmbarcaTech no IFCE, em 2025. O protótipo deu origem ao **BitControl**, no qual passei a usar comunicação USB HID/CDC e perfis de atalhos que acompanham o modo ativo do Blender.

## Demonstração

![Demonstração do BitBlender](bloggif_682d2ff63791f.gif)

## Controles

| Entrada | Ação no Blender |
| --- | --- |
| Joystick analógico | Navegar em modo livre ou orbital e girar o objeto selecionado nos eixos X ou Y |
| Pressão no joystick | Abrir o menu radial de ferramentas |
| Botão no GP5 | Acionar o zoom durante a navegação |
| Botão no GP6 | Ativar o reconhecimento de voz pelo microfone do computador |

A zona morta do joystick evita movimentos involuntários quando a alavanca está em repouso.

## Como funciona

O [firmware em C](embarcaHack.c) lê os dois eixos analógicos e os botões da BitDogLab. A Raspberry Pi Pico W envia os dados por UDP ao computador. O [script Python](BitBlender.py) interpreta os pacotes e aplica os movimentos à vista 3D ou ao objeto selecionado.

Uma mensagem com o joystick centralizado e os botões em repouso pode ter este formato.

```text
VRX=2048 VRY=2048 BTN=Solto ZOOM=Inativo comandoVoz=Inativo
```

O campo `comandoVoz` sinaliza o acionamento do botão. A captura do áudio e a solicitação de reconhecimento ao Google Cloud Speech-to-Text são feitas no computador.

## Reprodução da demonstração

Este repositório preserva o código do projeto apresentado no hackathon. Para reproduzir a montagem em outro ambiente, confira os pontos abaixo em uma cópia local.

1. **Firmware.** Use uma BitDogLab com Raspberry Pi Pico W e o Pico SDK. O [CMakeLists.txt](CMakeLists.txt) referencia `pico_sdk_import.cmake`, que precisa ser fornecido pelo SDK. Confira também a configuração de lwIP do ambiente.
2. **Rede.** Configure localmente a rede Wi-Fi e o IP do computador. O firmware arquivado envia pacotes para a porta UDP `8081`, enquanto o script Python escuta na `8080` por padrão. Para testar, use a mesma porta nas duas pontas.
3. **Python do Blender.** O script importa `SpeechRecognition`, `google-cloud-speech` e `google-auth`. A captura pelo microfone usa PyAudio. Mantenha as credenciais da conta de serviço fora do repositório.
4. **Blender.** Abra `BitBlender.py` no editor de texto da área **Scripting** e execute o script. Se a porta já estiver ocupada, verifique se o servidor UDP já foi iniciado no registro do complemento antes de usar **Iniciar Navegação**.

## Autor

[Tiago Lauriano Copelli](https://github.com/tiagocopelli) · Residência Tecnológica em Desenvolvimento de Software Embarcado — EmbarcaTech
