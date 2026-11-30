# TalesOfBerseriaRemastered Android Port â€” Experimental

**Experimental build / Projeto experimental**

## Downloads
- APK: TalesOfBerseriaRemastered.apk
- Dados (~90 MB): Tales Of berseria DADOS.7z

## Base / Credits
Port criado com auxÃ­lio de IA e baseado em grande parte no projeto de recompilaÃ§Ã£o N-Plus-Recomp:
https://github.com/sinxzinho97/N-Plus-Recomp

CrÃ©ditos e agradecimentos a sinxzinho97 e colaboradores pelo projeto base de recompilaÃ§Ã£o.

## Experimental status
Ainda experimental, sem testes de compatibilidade abrangentes. Desempenho, estabilidade e suporte a aparelhos podem variar.

## InstalaÃ§Ã£o
Extraia o arquivo de dados conforme as instruÃ§Ãµes do port/dispositivo e instale o APK. O projeto ainda estÃ¡ em fase experimental.

NÃ£o Ã© um port oficial e nÃ£o possui afiliaÃ§Ã£o com os detentores de direitos. 
## AtualizaÃ§Ã£o de skins (branch atualizacao-skins)

- Novos sprites de controles touch para phone/tablet e imagem de prÃ©via adicionados.
- No APK, somente assets/overlay/phone.png e assets/overlay/tablet.png foram substituÃ­dos; theme.tsv permaneceu idÃªntico ao original.
- APK de preparaÃ§Ã£o alinhado, sem assinatura final. A assinatura/publicaÃ§Ã£o aguardam confirmaÃ§Ã£o da chave original.
- **NÃ£o testado em aparelho.**

 
## Auditoria experimental de câmera (patches da pasta)

- Patches 0001-camera-por-arrasto e 0002-tema-berseria passaram no git apply --check e foram aplicados **somente em cópia isolada de auditoria** do nx2android, no commit base informado.
- A cópia de auditoria confirmou que o perfil USA 0100E0D01F224000 não existe nessa base; somente o perfil asiático 01003FD01F22E000 está presente.
- Portanto, a câmera por arrasto **não foi compilada** e não foi integrada ao APK. Não usar a biblioteca asiática na versão USA.
- APK de skins segue alinhado, mas sem assinatura final. Não testado no aparelho.
\n\n### APK skins disponibilizado (unsigned)\n- APK alinhado com skins, publicado no branch como arquivo unsigned.\n- Assinatura original indisponível: sem senha da keystore.\n- Não instalável até receber assinatura válida. Não substituir a instalação existente.\n- Para assinatura nova, instalação limpa será necessária e poderá apagar dados.\n
