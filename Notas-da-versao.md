# Atlas 4.2.0.4 Beta Full • Pré-lançamento

O instalador web baixa os componentes da edição completa, verifica tamanho e SHA-256 e inicia a instalação por usuário. Inclui HUD, reconhecimento e síntese de voz, Qwen e Ollama locais, Groq opcional, memória SQLite, Guardian, modo adulto opcional desligado por padrão, Modo Jogo e supervisor.

O painel Evolução consulta o repositório oficial quando autorizado. Pacotes incrementais precisam de assinatura válida e compatibilidade com esta base. A assinatura de módulos não substitui a assinatura do executável para o Windows.

O teste prolongado da instalação anterior não certifica esta montagem. Permanecem pendentes a validação em outras máquinas, a revisão completa das licenças de terceiros e a avaliação independente de privacidade. Esta versão é destinada à avaliação e não foi classificada como estável.


## Desempenho adaptativo

Em Ajustes → Testar desempenho, confira o último motor, o tempo até o primeiro token, a memória disponível e a aceleração detectada. Faça uma pergunta por voz, abra o painel e escolha Medir novamente. Sem amostra indica que a etapa ainda não foi observada. O teste básico verifica o hardware e o roteamento sem consumir créditos. Exportar JSON salva localmente dados técnicos, sem texto de conversa ou chave.

O Atlas prioriza o Groq em conversas comuns autorizadas. Se a nuvem falhar, a edição Full tenta o Qwen integrado quando há RAM livre. O Ollama permanece opcional. Dados privados e pedidos locais continuam sujeitos às permissões. A primeira execução pode demorar enquanto o modelo carrega.

Em máquinas com pouca memória, a opção Modelo leve oferece o Qwen3 0.6B Q8, com cerca de 640 MB e menor capacidade que o modelo 4B. Somente após autorização, o Atlas consulta o Hugging Face para baixar o arquivo e confere o SHA-256. O serviço recebe o IP. Consulte o [modelo oficial e a licença](https://huggingface.co/Qwen/Qwen3-0.6B-GGUF/tree/23749fefcc72300e3a2ad315e1317431b06b590a). Não há garantia de desempenho em 4 GB.

Para quem já instalou a edição web RC2, abra Ajustes → Evolução, escolha Beta, salve e clique em Verificar. Confirme o download e a instalação da atualização 4.2.0.4. Há uma opção de reversão dos módulos. Novas instalações usam apenas Atlas-Setup.exe.
