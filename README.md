# Atlas 4.2.0.4 Beta Full para Windows x64

**Pré-lançamento para avaliação.** Assistente pessoal com HUD, voz em português, memória local, Atlas Guardian, Qwen 3.5 4B e Ollama. Groq é opcional.

## [Baixar Atlas-Setup.exe](https://github.com/renanarp1997/atlas/releases/download/atlas-beta-4.2.0.4/Atlas-Setup.exe)

1. Baixe somente **Atlas-Setup.exe** pelo link acima.
2. Dê dois cliques e escolha **Baixar e instalar**. Mantenha a internet conectada durante o download de cerca de 3,75 GB. O instalador verifica cada componente automaticamente.
3. Escolha as permissões do seu perfil. Você pode conversar localmente ou configurar sua própria chave Groq.

Não é necessário instalar Python, Git ou um editor. Reserve 10 GB livres para a instalação. Recomendamos 16 GB de RAM. A validação em outros computadores ainda está pendente. O Windows pode alertar sobre fornecedor não verificado. Confira a procedência e preserve as proteções do sistema.

Em **Ajustes → Evolução**, escolha Beta para versões de avaliação ou Stable para as estáveis e ative a consulta diária para receber avisos de atualizações compatíveis. Download e instalação exigem confirmação. O canal Beta requer autorização separada.

[Manual](Manual-de-instalacao.md) · [Notas da versão](Notas-da-versao.md) · [Privacidade](Privacidade.txt) · [Termos](Termos.txt) · [Licenças](Licencas.zip) · [SHA-256](SHA256SUMS.txt)


## Desempenho adaptativo

Em Ajustes → Testar desempenho, confira o último motor, o tempo até o primeiro token, a memória disponível e a aceleração detectada. Faça uma pergunta por voz, abra o painel e escolha Medir novamente. Sem amostra indica que a etapa ainda não foi observada. O teste básico verifica o hardware e o roteamento sem consumir créditos. Exportar JSON salva localmente dados técnicos, sem texto de conversa ou chave.

O Atlas prioriza o Groq em conversas comuns autorizadas. Se a nuvem falhar, a edição Full tenta o Qwen integrado quando há RAM livre. O Ollama permanece opcional. Dados privados e pedidos locais continuam sujeitos às permissões. A primeira execução pode demorar enquanto o modelo carrega.

Em máquinas com pouca memória, a opção Modelo leve oferece o Qwen3 0.6B Q8, com cerca de 640 MB e menor capacidade que o modelo 4B. Somente após autorização, o Atlas consulta o Hugging Face para baixar o arquivo e confere o SHA-256. O serviço recebe o IP. Consulte o [modelo oficial e a licença](https://huggingface.co/Qwen/Qwen3-0.6B-GGUF/tree/23749fefcc72300e3a2ad315e1317431b06b590a). Não há garantia de desempenho em 4 GB.

Para quem já instalou a edição web RC2, abra Ajustes → Evolução, escolha Beta, salve e clique em Verificar. Confirme o download e a instalação da atualização 4.2.0.4. Há uma opção de reversão dos módulos. Novas instalações usam apenas Atlas-Setup.exe.
