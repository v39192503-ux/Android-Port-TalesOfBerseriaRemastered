# Tales of Berseria Remastered Android Port — Experimental

## Downloads
- APK base: TalesOfBerseriaRemastered.apk
- Dados (~90 MB): pacote de dados separado, conforme instruções do port.

## Base / Credits
Projeto baseado em grande parte no N-Plus-Recomp:
https://github.com/sinxzinho97/N-Plus-Recomp

Créditos a sinxzinho97 e colaboradores.

## Skin controls update (branch atualizacao-skins)
- Sprites touch atualizados para phone e tablet.
- Somente assets/overlay/phone.png e assets/overlay/tablet.png foram substituídos; theme.tsv preservado.
- APK assinado com nova chave RSA 3072 bits e validado (apksigner verify e zipalign -c).
- Certificado SHA-256: 95f62856ae235d572dc9b39ecba58293dacfbf4b153a573b6d75b2e5b7d28c1c
- Keystore e senha de assinatura não incluídas.

**Compatibilidade de instalação:** assinatura nova não permite atualização direta sobre a versão assinada com a chave original. Instalação limpa pode ser necessária e desinstalar o app pode apagar saves/dados. Faça backup antes.

**Não testado no dispositivo.**

## Camera patch audit (experimental)
- Patches passaram git apply --check e foram aplicados em cópia isolada de auditoria.
- Perfil USA 0100E0D01F224000 não estava disponível na base; somente perfil asiático encontrado.
- Patch de câmera não foi compilado nem integrado; não usar biblioteca asiática no perfil USA.

Projeto experimental, não oficial e sem afiliação com os detentores dos direitos.
