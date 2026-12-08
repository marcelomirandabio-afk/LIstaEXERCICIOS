# Listas por Aluno

App para professores que transforma boletins de desempenho de simulados (PDF) em listas de exercícios personalizadas para cada aluno.

## O que faz

- **Gerar listas:** lê vários boletins em PDF de uma vez, identifica as habilidades (Matriz ENEM, códigos H) e os assuntos em que cada aluno errou e monta uma lista em PDF. As questões vão da mais fácil para a mais difícil e o gabarito comentado fica no final.
- **Banco de questões:** importa PDFs de listas dos professores, separa e classifica as questões (disciplina, assunto, H, nível, resposta) e só as salva depois da revisão do professor. As listas misturam questões do banco com questões inéditas geradas por IA.
- **Histórico dos alunos:** guarda as listas de cada aluno, marca os assuntos reincidentes e mostra gráficos dos assuntos que mais se repetem, por aluno e no geral.
- Padrões ENEM, ACAFE e UFSC (somatória). Expoentes e índices (2ˣ, H₂O) aparecem formatados no PDF.

## Como funciona

É uma página HTML única (`index.html`) feita para rodar como artefato do Claude (claude.ai). Ela usa recursos do Claude:

- `sample`: IA para ler os boletins e gerar ou classificar questões
- `db`: armazenamento do banco de questões e do histórico
- `downloads`: download dos PDFs e do .zip

Bibliotecas: pdf.js (leitura de PDF), jsPDF (geração de PDF) e JSZip.

**Fora do Claude a página abre, mas não funciona:** a IA, o banco e o histórico dependem do ambiente do Claude. Para rodar de forma independente, seria preciso trocar essas partes por uma API de IA e um banco de dados próprios.

## Autor

Prof. Marcelo Miranda, Colégio Fleming Criciúma.
