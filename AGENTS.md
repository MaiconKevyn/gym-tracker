# Gym Tracker · Instruções para agentes

## Quando publicar

Toda tarefa que implementar uma funcionalidade ou modificar o app termina com uma nova versão Android estável publicada no GitHub e disponível para o Obtainium. Isso vale também para correções, mudanças visuais, textos no app, desempenho, dependências e configurações que alterem o APK. O usuário já autorizou essas publicações. Prossiga dos testes à publicação e à verificação pública sem pedir nova confirmação.

Agrupe as alterações da mesma entrega em uma versão. Mudanças exclusivamente em documentação, como a edição deste arquivo, dispensam um novo APK.

## Implementação

- Preserve o funcionamento offline, os dados existentes e os treinos em andamento. Exercite migrações com dados da versão pública anterior.
- Siga o tema Athletic Performance e use os termos em português que já aparecem na interface. Reaproveite as regras de treino, descanso e persistência existentes.
- Ao corrigir um bug, reproduza o problema, corrija a causa e acrescente um teste de regressão quando a cobertura existente não detectar a falha.

## Usabilidade antes de cada publicação

Teste o APK **assinado de release** em um aparelho ou emulador Android. Use dados de teste. O Galaxy S23 Ultra é o aparelho de referência. Cubra também uma tela compacta e fonte ampliada nas telas alteradas.

1. Instale a versão pública anterior, salve um treino e deixe outro em andamento. Instale o novo APK por cima com `adb install -r`. Confira o histórico, as cargas e a retomada da sessão. Verifique também a primeira abertura em uma instalação limpa separada.
2. Sem rede, percorra **Hoje → Iniciar treino → ajustar carga e repetições → Concluir série → Descanso → finalizar e salvar → Histórico**. Pause e retome o descanso, mande o app para segundo plano e reabra. Confira o tempo e os valores salvos.
3. Percorra a funcionalidade alterada pelo caminho que o usuário encontra na interface. Teste voltar pelo Android, cancelar, repetir um toque rapidamente e reabrir. Confira que essas ações preservam entradas confirmadas e evitam registros duplicados.
4. Nas telas alteradas, confira legibilidade, contraste, rótulos acessíveis, áreas de toque e rolagem. Com o teclado aberto ou a fonte ampliada, confirme que os controles principais continuam visíveis ou alcançáveis. Em mudanças que afetam listas ou gravações, teste também com histórico extenso.

Se encontrar falha de usabilidade, perda de dados, travamento ou regressão, corrija e repita os testes afetados antes de publicar. Registre o ambiente e os fluxos efetivamente verificados. Se houver um bloqueio externo, informe qual validação ou etapa da publicação ficou pendente.

## Versão, assinatura e Obtainium

1. Confira a última release em `MaiconKevyn/gym-tracker`. Escolha uma versão inédita e superior à publicada. Atualize `version` e incremente `androidVersionCode` em `package.json`. Sincronize a versão no `package-lock.json`.
2. No projeto de desenvolvimento, execute `scripts/release-android.sh` com JDK 21 e o SDK Android. O script executa `npm test`, sincroniza o Capacitor, compila e verifica a assinatura. Preserve o identificador `br.com.gymtracker.athletic` e o certificado de distribuição para permitir atualização sobre a instalação existente.
3. Conclua os testes de usabilidade acima no arquivo `entrega/Gym-Tracker-Athletic-<versão>.apk`. Publique esse mesmo arquivo como único APK da release estável, com a tag `v<versão>`, marcada como mais recente, e notas em português sobre o que mudou para o usuário. Mantenha código-fonte do app, dados de treino, chaves e credenciais fora do repositório público de distribuição.
4. Consulte a última release sem autenticação, confirme a tag e baixe o APK pelo link público. Compare o SHA-256 com o arquivo assinado que passou nos testes. Se a publicação for interrompida, confira o estado da tag e dos anexos antes de repetir a operação. Preserve as versões já distribuídas.
5. Informe a versão, o link da release, os testes realizados e eventuais limitações. Para adicionar o app ao Obtainium, forneça [a URL do repositório](https://github.com/MaiconKevyn/gym-tracker).

## Descrições de merge request

Quando uma mensagem começar com `/make-mr`, use a skill pessoal `make-mr` e trate o restante da mensagem como notas do autor para a descrição.
