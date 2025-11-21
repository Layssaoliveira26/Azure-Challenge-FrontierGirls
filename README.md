# Github Trender Agent
O presente agente foi construído na Azure com uso da ferramenta AI Foundry. O objetivo dela é facilitar a busca de repositórios consolidados no github na área de python e retornar tanto os dados deles como a forma de clonagem, a fim de facilitar a pesquisa desses dados. 

## Passo a passo de funcionamento da plataforma
1.O usuário deve enviar o comando "return py" para receber uma lista de repositórios mais famosos de python.

2.O agente faz um análise da base de conhecimento cadastrada(um arquivo json).

3.O agente retorna os nomes, criadores, quantidades de estrelas e links dos repositórios, assim como os respectivos comandos de git necessários para fazer a clonagem deles.

## Por que essa função foi escolhida? Qual problema ela resolve?
Essa função de busca para o agente foi escolhida pois no curso de Cisco que estamos fazendo simultaneamente com o da Azure, estamos estudando python e tenho buscado me aprofundar na linguagem e entender um pouco mais sobre ela observando projetos práticos. Em meio a isso, resolvi utilizar os conteúdos de ambos os cursos e construir um agente que pudesse trazer esses dados sobre tais repositórios de python, pois esse retorno permitiria que eu não precisaria buscar manualmente quais seriam esses repositórios, os dados deles e o link para clonagem.

## Etapas de construção do agente
1.Clicar em implantar um modelo e escolher a opção básica:

![alt text](imgs/image-1.png)

2.Escolhido modelo gpt-4o-mini e confirmar a implantação dele

![alt text](imgs/image-2.png)

3.Após implantar o modelo, ir na opção do menu "agente" e clicar em "próximo"

![alt text](imgs/image-3.png)

4.Escolher modelo 4o-mini, confirmar e implantar

![alt text](imgs/image-4.png)

5.Preencher agente com seus dados, como: nome, descrição, instruções(indicado exatamente quais ações ele precisava fazer e o que ele não devia fazer) e conhecimento(repassada base de conhecimento json do github)

- Descrição:
Você é um agente que pesquisa e retorna dados dos repositórios mais famosos do github ligados a python.

- Instrução:
Agente que sempre que eu digito "return py" pesquisa os 3 repositórios mais populares do github ligados a python, e retorna os dados deles, como: nome, dono, quantidade de estrelas e url. Além disso, trás os comandos de clone para os repositórios. Não responda ou faça ações que não sejam relacionadas a isso.

![alt text](imgs/challenge-azure-4.png)

![alt text](imgs/challenge-azure-2.png)

6.Após clicar para testar no foundry, foram feitos testes de funcionamento do agente através do comando "return py"

![alt text](imgs/challenge-azure.png)

7.Feito também teste para verificar o retorno do agente em caso de pedido de ação que não estava relacionado a função dele

## Fontes utilizadas:
- https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ready/azure-best-practices/resource-abbreviations
- https://learn.microsoft.com/en-us/azure/ai-foundry/agents/concepts/model-region-support?view=foundry-classic&tabs=global-standard
- https://medium.com/@crackcerts/understanding-resource-groups-in-azure-cloud-79abb15b20c3
- https://github.com/Miyake-Diogo/AzureFrontierGirls-AI-Challenge?tab=readme-ov-file