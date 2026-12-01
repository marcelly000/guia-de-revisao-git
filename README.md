# guia-de-revisao-git

Mini guia de revisão de Versionamento e Colaboração.

## Integrantes
- Aluno A: Marcelly Vitória
- Aluno B: Gabriel Rosa

## O que tem aqui
- glossario.md: oito termos de versionamento
- github-flow.md: os seis passos do fluxo
- combinados.md: o dia de estudo da dupla

## Nossas respostas

### 1. O diff
No commit de ajuste, a linha em vermelho era "Dia de estudo: a definir" e a linha em verde era "Dia de estudo: quinta-feira". O vermelho (com −) mostra o que saiu do arquivo e o verde (com +) mostra o que entrou. Quando uma linha é editada, ela aparece como uma linha vermelha com a versão antiga seguida de uma verde com a versão nova.

### 2. O conflito
Um conflito acontece quando duas branches mudam o mesmo trecho do mesmo arquivo de formas diferentes e o Git não consegue decidir sozinho qual versão manter. Não é erro de ninguém: é só o aviso de que duas pessoas mexeram no mesmo lugar e uma pessoa precisa decidir.

Os três marcadores que apareceram foram:
- `<<<<<<< docs/dia-b`: começa a versão da nossa branch (quinta-feira);
- `=======`: separa as duas versões;
- `>>>>>>> main`: termina a versão que já estava na main (terça-feira).

O texto final ficou: `Dias de estudo: quinta-feira`. Escolhemos assim porque na terça ficamos o dia todo na escola. Depois apagamos as três linhas de marcadores, clicamos em Mark as resolved e fizemos o Commit merge.

### 3. A revisão
"Sugiro melhorar a definição de merge, incluindo que esse processo permite integrar as alterações de uma branch em outra." - Foi específico, sugeriu solução e reconheceu algo bom. 
"Explicação bem organizada. Acrescentar mais sobre a importancia de revisar o código antes de fazer a merge." - Foi específico, sugeriu solução e reconheceu algo bom.
Antes do ajuste usamos a opção Request changes e, depois do ajuste, a opção Approve, seguida do merge.

### 4. Segurança
Não, a informação não estaria segura. Apagar o telefone no commit seguinte só o remove da versão atual dos arquivos. O commit anterior continua no histórico e, como o repositório é público, qualquer pessoa pode abrir esse commit e ver o dado. Por isso o certo é nunca publicar. Outros tipos de informação que nunca devem ser publicados: senhas e chaves de acesso (tokens, chaves de API) e endereço residencial ou documentos pessoais, como CPF.
