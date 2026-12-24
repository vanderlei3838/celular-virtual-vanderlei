# Celular Virtual Vanderlei

Celular virtual gratuito e de **código aberto (licença MIT)**: um celular dentro do celular, pelo link.

**Usar agora:** https://vanderlei3838.github.io/celular-virtual-vanderlei/?v=2

## Como funciona

1. Abra o link no celular.
2. Na primeira abertura, cadastre seu nome ou apelido.
3. O app gera o **seu número virtual** (8 números, ex.: `3838-2026`). Você pode escolher/trocar os 4 últimos números; se repetir com alguém online, o app ajusta para o número continuar único entre quem está online.
4. O cadastro fica salvo no seu aparelho. Seu número aparece na tela inicial, no Telefone e nos Ajustes, com botões para copiar e compartilhar o link.
5. Compartilhe o link: cada pessoa que abrir cadastra o próprio número virtual e aparece na lista de usuários online.
6. Pelo **Telefone**, disque o número virtual de outro usuário online ou toque em **Ligar** na lista. A outra pessoa recebe a chamada no app e pode aceitar ou recusar. Tem toque, cronômetro, mudo e desligar.
7. Em **Mensagens**, converse por número virtual com usuários online. Dá para apagar a própria mensagem e bloquear um número neste aparelho.
8. Também tem Câmera (só liga ao apertar), Fotos, Relógio, Calculadora, Notas, Ajustes, Vanderlei Apps, Jogos, Mobilidade e Calendário. Dá para instalar como aplicativo pelo botão no topo.

## Limites honestos

- **Não é chip** e **não é número telefônico real**: é um número virtual interno deste app.
- **Não liga para telefone real** nem recebe ligação de fora do app.
- **Precisa de internet** (Wi-Fi ou dados móveis). Código aberto não significa offline.
- Só recebe chamada/mensagem quem está **online com o app aberto**. Não chama com o app fechado.
- **Sem histórico no servidor**: as conversas ficam salvas no aparelho de quem participou; quem abrir depois pode não ver mensagens antigas.
- Não pedimos seu número real de celular. O nome/apelido e o número virtual de quem está online aparecem para os outros usuários online.
- O microfone só é pedido ao ligar ou aceitar uma chamada; a câmera só ao apertar o botão dela.
- Em algumas redes (NAT/operadora), a voz da chamada pode não conectar. Tente outra internet.

## Tecnologia

- HTML/CSS/JavaScript puro, instalável como PWA (manifest + service worker).
- Presença, mensagens e sinalização de chamada pelo Supabase Realtime (plano gratuito, broadcast/presence, sem tabela própria).
- Voz da chamada por WebRTC entre os dois aparelhos.
- Sem custo e sem cartão para usar.

## Código aberto

Licença MIT — veja o arquivo `LICENSE`. Qualquer pessoa pode baixar, estudar, modificar e publicar a própria cópia, mantendo o aviso de copyright.
