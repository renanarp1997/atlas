# Instalar e configurar o Atlas Full

## Antes de baixar

| Recurso | Mínimo previsto para avaliação | Recomendado |
|---|---|---|
| Sistema | Windows 10 x64 | Windows 11 x64 |
| Memória | 8 GB para uso leve, sem garantia de IA local | 16 GB ou mais para Qwen |
| Disco | 3,75 GB para baixar e aproximadamente 4,33 GB para o conteúdo instalado, mais espaço temporário | 10 GB livres após o download, com espaço adicional para modelos e backups |
| Áudio | Microfone para comandos de voz e saída de áudio para ouvir respostas | Headset para reduzir eco |
| Internet | Necessária para baixar os arquivos e usar serviços online | Opcional após instalar para tarefas locais |

Os valores são estimativas de planejamento. Não há mínimo de RAM homologado em várias máquinas. O desempenho local depende da CPU e da memória disponível.

## Passo a passo

1. Salve Atlas-Setup.exe, Atlas-Setup-1.bin e Atlas-Setup-2.bin juntos. Aguarde a conclusão dos três downloads. Evite nomes com sufixos como “(1)”.
2. Compare o SHA-256 de cada arquivo com SHA256SUMS.txt de uma fonte confiável, usando um verificador de arquivos de sua confiança. Se houver diferença ou dúvida sobre a origem, interrompa. Não desative o SmartScreen ou o antivírus.
3. Abra somente Atlas-Setup.exe. Se aparecer um pedido de disco, confira se as duas partes estão na mesma pasta e pertencem à mesma versão. Não tente extrair nem concatenar os arquivos.
4. Leia os termos e a política de privacidade. Escolha a pasta do programa. O menu Iniciar terá atalhos para o Atlas e o manual. O atalho na área de trabalho vem selecionado. Iniciar com o Windows é opcional.
5. Conclua e abra o Atlas. Escolha suas permissões, voz e preferências de memória no assistente inicial. Use sua própria conta do Windows para manter os dados separados.
6. Para conversar offline, use o modelo local incluído. A primeira resposta pode demorar enquanto o modelo é carregado. Para usar Groq, crie sua própria chave em [Groq Console](https://console.groq.com/keys) e configure-a somente no Atlas. Confira o plano e as cotas da sua organização. O aplicativo não verifica o plano pela chave.

## Controles e dados

Com a conversa ativa, faça a próxima pergunta sem repetir o nome do assistente. “Atlas, pare” encerra a conversa e oculta o HUD. A pausa do microfone é persistente. Para voltar, use Retomar no HUD ou Ligar microfone na bandeja. Para encerrar o programa, escolha Sair na bandeja.

Revise os fatos em Ajustes → Memórias e identidade. O modo adulto é opcional, exclusivo para maiores de idade e começa desligado. O perfil do usuário fica em %LOCALAPPDATA%\Atlas. Não entregue essa pasta a outras pessoas.

## Atualizar ou remover

Guarde o instalador e as duas partes da mesma versão. Antes de atualizar, faça um backup privado. A atualização manual usa a mesma pasta. Para remover, escolha Desinstalar Atlas no menu Iniciar. Responda **Não** à exclusão dos dados para manter histórico, preferências e credenciais. Excluir os dados pode ser irreversível.
