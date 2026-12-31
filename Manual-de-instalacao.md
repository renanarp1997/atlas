# Instalação do Atlas Full

O alvo é Windows 10 ou 11 de 64 bits, com internet durante a instalação e aproximadamente 10 GB livres no disco do sistema. Recomendamos 16 GB de RAM para o modelo local. Máquinas com 8 GB podem ter lentidão. Use um microfone e uma saída de áudio para conversar por voz.

## Passo a passo

1. Na [página oficial](https://github.com/renanarp1997/atlas/releases/tag/atlas-beta-4.2.0.4), baixe apenas **Atlas-Setup.exe**. As partes Atlas-Full são componentes internos. O código-fonte do GitHub não é o instalador.
2. Confira a origem e o SHA-256. O aplicativo ainda não tem assinatura Authenticode de fornecedor verificado. Preserve as proteções do Windows. Se houver divergência, interrompa.
3. Abra Atlas-Setup.exe e clique em **Baixar e instalar**. Aguarde a transferência de cerca de 3,75 GB e a verificação dos arquivos. Em caso de falha, confira a rede e o espaço livre antes de tentar de novo.
4. Leia os termos, escolha a pasta e os atalhos. A inicialização com o Windows é opcional.
5. No primeiro uso, configure a voz, o microfone e a memória. Para usar o Groq, configure sua própria chave no Atlas e verifique o plano na sua conta. Nunca envie a chave ao distribuidor. O Qwen funciona localmente após a instalação.
6. Com microfone autorizado, diga “Atlas, abrir”, pergunte as horas e diga “Atlas, pare”. Para desligar a escuta, pause o microfone na bandeja. Para encerrar, escolha Sair.

## Atualizações e remoção

Abra Ajustes → Evolução, escolha Beta para receber versões de avaliação ou Stable para as estáveis, marque a consulta diária e salve. O Atlas procura pacotes compatíveis publicados em renanarp1997/atlas. A consulta pode ser adiada durante jogos, conversas e horários de silêncio. Uma nova versão exige confirmação para baixar e outra para instalar. O canal Beta é opcional. Mudanças no próprio atualizador, nos modelos ou nas dependências podem exigir outro instalador completo.

Os dados permanecem no perfil do Windows, em %LOCALAPPDATA%\Atlas. Guarde backups particulares antes de atualizar. Na remoção pelo menu Iniciar, responda Não à exclusão dos dados para preservar as conversas e configurações.


## Desempenho adaptativo

Em Ajustes → Testar desempenho, confira o último motor, o tempo até o primeiro token, a memória disponível e a aceleração detectada. Faça uma pergunta por voz, abra o painel e escolha Medir novamente. Sem amostra indica que a etapa ainda não foi observada. O teste básico verifica o hardware e o roteamento sem consumir créditos. Exportar JSON salva localmente dados técnicos, sem texto de conversa ou chave.

O Atlas prioriza o Groq em conversas comuns autorizadas. Se a nuvem falhar, a edição Full tenta o Qwen integrado quando há RAM livre. O Ollama permanece opcional. Dados privados e pedidos locais continuam sujeitos às permissões. A primeira execução pode demorar enquanto o modelo carrega.

Em máquinas com pouca memória, a opção Modelo leve oferece o Qwen3 0.6B Q8, com cerca de 640 MB e menor capacidade que o modelo 4B. Somente após autorização, o Atlas consulta o Hugging Face para baixar o arquivo e confere o SHA-256. O serviço recebe o IP. Consulte o [modelo oficial e a licença](https://huggingface.co/Qwen/Qwen3-0.6B-GGUF/tree/23749fefcc72300e3a2ad315e1317431b06b590a). Não há garantia de desempenho em 4 GB.

Para quem já instalou a edição web RC2, abra Ajustes → Evolução, escolha Beta, salve e clique em Verificar. Confirme o download e a instalação da atualização 4.2.0.4. Há uma opção de reversão dos módulos. Novas instalações usam apenas Atlas-Setup.exe.
