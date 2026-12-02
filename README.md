<a id="topo"></a>

<div align="center">

<img src="imagens/cabecalho-stella-acqua.png" alt="Stella Acqua — Sistema Integrado para a Detecção Inteligente de Poluentes como Subsídio para Gestão e Uso de Corpos Hídricos" width="100%">

*Trabalho de Conclusão de Curso em Engenharia de Computação · Instituto de Educação Superior de Brasília (IESB)*

<br>

[🛶 O ASV](#o-asv) &nbsp;·&nbsp; [🧩 Por dentro](#por-dentro-do-asv) &nbsp;·&nbsp; [🌐 Site](#o-sistema-web) &nbsp;·&nbsp; [🧠 IA](#detecção-de-resíduos-por-câmera) &nbsp;·&nbsp; [🧱 Dificuldades](#dificuldades-enfrentadas) &nbsp;·&nbsp; [🔭 Futuro](#lacunas-e-propostas-para-trabalhos-futuros) &nbsp;·&nbsp; [👥 Equipe](#equipe)

</div>

> 🔒 **Esta é a vitrine pública do projeto.** Ela mostra o que o Stella Acqua faz e os resultados obtidos. O código-fonte, os
> modelos, os dados, o firmware e os projetos de hardware ficam em um repositório privado. **Todos os direitos reservados**:
> o conteúdo pode ser visto, mas não pode ser copiado nem usado sem autorização (ver [`LICENSE`](LICENSE)).

---

## O ASV

<div align="center">

<img src="imagens/asv-na-piscina.jpg" alt="O ASV Stella Acqua na piscina durante os testes" width="85%">

<sub><em>O protótipo durante os testes em piscina.</em></sub>

</div>

<br>

O **Stella Acqua** é um barco autônomo do tipo **catamarã** (*Autonomous Surface Vehicle*, ASV). Ele percorre sozinho uma rota
definida pelo operador, ou varre uma área de água, e registra dados enquanto navega: posição, rumo, bateria e obstáculos. Um **site**
permite planejar a missão, acompanhá-la em tempo real e consultar os relatórios depois. A embarcação usa materiais simples e de
fácil reposição (tubos de PVC, boias de espuma, garrafas PET), leva um painel solar e se comunica pela rede 4G.

<div align="center">

<img src="imagens/estrutura-vista-geral.jpg" alt="Vista geral da embarcação, com seus elementos numerados" width="75%">

</div>

| | |
|---|---|
| 🗺️ **Planejamento de missões** | Rotas ponto a ponto ou varredura de áreas em faixas paralelas, definidas sobre mapa |
| 🧭 **Navegação autônoma** | Seguimento de rota com correção de rumo, contorno de obstáculos e retorno automático à origem |
| 📡 **Monitoramento em tempo real** | Posição, rumo, bateria, motores e sonares, com notificações de eventos |
| 🔥 **Mapa de concentração de resíduos** | Regiões varridas por período (dados de demonstração identificados com selo) |
| 📄 **Relatórios em PDF** | Relatório de cada missão, com histórico |
| 🔐 **Controle de acesso** | Perfis de administrador, operador e auditor |

## Por dentro do ASV

O ASV tem **dois subsistemas**: o **cérebro** (ESP32-S3, no topo do mastro), que navega, se comunica e traz a câmera, e o **músculo**
(ESP32 WROOM, na caixa estanque), que aciona os motores e protege a embarcação.

<div align="center">

<img src="imagens/vista-raio-x.jpg" alt="Vista em raio X do ASV, com os componentes numerados" width="85%">

<sub><em>Vista em raio X (composição ilustrativa a partir de fotografias do protótipo).</em></sub>

</div>

**Segurança:** a ESP32 WROOM tem a palavra final: sem comando válido por 1,2 segundo, desliga os motores; os sonares impedem movimentos
que levariam a obstáculos; e, sem comunicação com o servidor por 15 minutos, o ASV retorna sozinho à origem.

## O sistema web

<div align="center">

<img src="imagens/site-monitoramento.png" alt="Tela de Monitoramento da missão em tempo real" width="70%">

</div>

<table>
<tr>
<td width="50%"><img src="imagens/site-historico.png" alt="Histórico de missões, com relatório em PDF"><br><sub><em>Histórico de missões, com relatório em PDF.</em></sub></td>
<td width="50%"><img src="imagens/site-banhistas.png" alt="Mapa de concentração de resíduos, com dados de demonstração"><br><sub><em>Mapa de concentração de resíduos (dados de demonstração).</em></sub></td>
</tr>
</table>

<div align="center">

<img src="imagens/site-configuracoes.png" alt="Tela de Configurações: operadores, estado do barco e da conexão, modo demonstração e referência do firmware" width="70%">

<sub><em>Configurações: operadores, estado do barco e da conexão, modo demonstração e referência do firmware.</em></sub>

</div>

## Detecção de resíduos por câmera

A câmera OV2640 e um modelo **FOMO** quantizado em INT8 rodam na própria ESP32-S3 para reconhecer resíduos sólidos flutuantes, sem
enviar vídeo pela rede. Abaixo, uma foto real da câmera do ASV, o que o modelo recebe (96×96 pixels) e a grade 12×12 que ele devolve.

<div align="center">

<img src="imagens/da-camera-a-deteccao.jpg" alt="Foto da câmera do ASV com uma lata flutuando, o tensor 96×96 que o modelo recebe e a grade 12×12 de probabilidades com a detecção" width="100%">

<sub><em>Exemplo escolhido entre as 58 fotos do piloto, com o modelo v9 em INT8. Na piscina, com o limiar 0,5, o modelo encontra
cerca de um terço dos objetos (recall 0,33). A faixa cinza cobre uma região recortada por privacidade.</em></sub>

</div>

| | |
|---|---|
| ⚡ **Velocidade** | 8,07 quadros por segundo na ESP32-S3 (meta mínima: 2) |
| 🧮 **Memória** | 293 KiB de arena e modelo |
| 🎯 **Acerto (F1)** | F1 por objeto de 0,69 no benchmark público (5.520 imagens) |
| 🏊 **Fotos reais** | F1 de 0,79 em 58 fotos de piscina com a câmera do ASV: resultado exploratório, 7 objetos |
| ⚠️ **Limites** | Sem teste em lago; em água só, o modelo alarmou em 15% dos quadros na placa real; classe orgânica sem exemplos |

<div align="center">

<img src="figuras/publico_vs_piscina.svg" alt="Melhor F1 de cada modelo no teste público e nas fotos da piscina" width="100%">

</div>

> 📊 O **painel interativo** (inferências célula a célula, fotos da câmera e gráficos) está em [`painel/`](painel/painel-visao.html).
> Para abri-lo no navegador: [dx1one.github.io/stella-acqua-vitrine/painel/painel-visao.html](https://dx1one.github.io/stella-acqua-vitrine/painel/painel-visao.html).

## Status

| | |
|---|---|
| ✅ **Funcionando** | Sistema web completo (planejamento, monitoramento, histórico, mapa de concentração e relatórios em PDF) e controle de navegação validado em simulação |
| 🌊 **Em andamento** | Ensaios em água: já foram realizados testes em piscina |
| 🧪 **Em experimentos** | Detecção de resíduos por câmera, medida em benchmark isolado. Ainda não integra o firmware de produção: houve só testes isolados da câmera |
| 🔭 **Trabalho futuro** | Teste e implementação completos da câmera em missões, com inferência em tempo real; testes em lago |

## Dificuldades enfrentadas

Os principais desafios foram de natureza geral, comuns a projetos que unem hardware, software e testes em ambiente real.

| | |
|---|---|
| 🛡️ **Integridade dos componentes sensíveis** | Garantir que eletrônica, sensores, câmera e lentes se mantivessem íntegros ao longo de todo o ciclo de pesquisa, desenvolvimento e testes, em uma embarcação que lida com água, vibração e manuseio frequente. Uma lente quebrada, por exemplo, exigiu refazer premissas do projeto |
| 🧪 **Do simulado ao real** | Implementar com exatidão, na vida real, o que foi simulado e planejado. O comportamento em simulação nem sempre se repete na água: sensores, iluminação, ruído e tempo de resposta mudam o resultado. Na estrutura, o planejamento previa medidas precisas para cada seção, mas o encaixe e as dimensões reais dos canos de PVC não saíram perfeitos, o que exigiu ajustes durante a montagem |
| 🔗 **Integração entre subsistemas** | Fazer navegação, comunicação 4G, sensores e câmera conviverem no mesmo hardware, com limites de pinos, memória, energia e processamento. A primeira versão da placa não comportava tudo ao mesmo tempo e precisou ser redesenhada |
| 🌊 **Dados públicos × cenário real** | Modelos que se saíram bem em benchmarks públicos nem sempre se saíram bem na nossa câmera e na nossa água. Representar bem o ambiente real exige dados do próprio ambiente |
| 📏 **Métricas e validação** | Definir o que medir e como: uma métrica mal escolhida pode esconder problemas (por exemplo, falsos alarmes em água sem resíduos) ou exagerar resultados. Foi preciso separar benchmark isolado de desempenho em campo |
| 🐞 **Erros silenciosos** | Falhas que não geram erro visível, como um detalhe de treinamento que passou despercebido por várias rodadas, exigem auditoria constante e documentação dos experimentos |
| ⏳ **Tempo, recursos e acesso** | Prazo curto, treinamento em computador sem GPU e poucas janelas de teste em água limitaram o número de ciclos de experimento e de coleta de dados |

## Lacunas e propostas para trabalhos futuros

O que o projeto deixa em aberto e que poderia ser explorado em uma eventual continuidade, em ordem aproximada de prioridade.

1. **Integrar a câmera ao firmware de produção.** A placa v2.0 foi desenhada para isso, mas só houve testes isolados. É preciso medir o sistema completo (câmera, Wi-Fi/MQTT, modem 4G e navegação ao mesmo tempo): quadros por segundo, memória e consumo de energia.
2. **Fechar o laço entre visão e navegação.** O erro de guinada calculado a partir da posição do resíduo na imagem está projetado, mas não foi implementado nem testado em água.
3. **Coletar dados no caminho real da câmera.** Mais sessões gravadas com o mesmo pipeline da placa, incluindo cenas só de água, objetos grandes, transparentes e flutuando de verdade, luz variada (sol, sombra, fim de tarde) e um conjunto de teste congelado para medir sem viés.
4. **Reduzir falsos alarmes.** Votação entre quadros consecutivos (já simulada, mas não medida em vídeo real), limiar calibrado em campo e *hard negatives* (reflexos, espuma, glare). Reportar falsos alarmes por minuto, não só F1.
5. **Controle de exposição e cor.** Um supervisor da câmera que estabilize o balanço de branco, evite subexposição e descarte quadros em transição.
6. **Ajuste fino com dados reais.** Em testes exploratórios, poucas dezenas de fotos da piscina já elevaram bastante o recall em objetos novos. Falta repetir o protocolo com sessões inteiras retidas para validar de verdade.
7. **Resíduos orgânicos e subtipos.** Dados de vegetação e galhos à deriva (distinguindo da vegetação enraizada na margem) e rótulo de subtipo (plástico, metal, vidro, papel...) para estatísticas por tipo de resíduo.
8. **Alcance maior.** Entrada de 128 a 160 pixels para detectar objetos de 10 cm até ≈ 3 m, avaliando o custo em velocidade.
9. **Testes em lago.** Água turva, marola e vegetação real do Lago Paranoá, ainda não testados.
10. **Energia e metas revisadas.** Medir a potência do subsistema de visão com o sensor INA226 e fixar metas por objeto, por condição e em falsos alarmes por minuto.

> ⚠️ Os números deste repositório vêm de benchmarks isolados e de uma única sessão exploratória em piscina (58 fotos, 7 objetos). Eles indicam o que funciona e o que falta, mas **não** são métricas de desempenho em campo.

## Equipe

| | |
|---|---|
| **Diogo Freitas Machado** | [GitHub](https://github.com/DX1ONE) · [LinkedIn](https://www.linkedin.com/in/diogofmachado/) |
| **Elisa Nunes de Freitas** | [GitHub](https://github.com/elisanuness) · [LinkedIn](https://www.linkedin.com/in/elisa-nunes-de-freitas-47a049293/) |

**Orientador:** Prof. Paulo Henrique Moreira de Carvalho Faria.

📄 **Licença:** todos os direitos reservados. Para autorização de uso ou acesso ao código, entre em contato com os autores pelos perfis acima. Ver [LICENSE](LICENSE).

<br>

<div align="center">

[⬆️ Voltar ao topo](#topo)

</div>
