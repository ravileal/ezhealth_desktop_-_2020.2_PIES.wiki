## Modelo de Features

![](https://github.com/ravileal/ezhealth_desktop_-_2020.2_PIES/blob/main/docs/Imagens/feature_model.png)

Modelo gerado a partir do [FeatureIDE ](https://github.com/FeatureIDE/FeatureIDE).

## Descrição das Features do domínio

| **ID** | **Features** | **Descrição** | **Tipo** |
| --- | --- | --- | --- |
| [FT-1] | Monitoramento alimentação | O sistema deve permitir ao usuário realizar o monitoramento dos alimentos que ele ingere durante o dia. Além disso, o usuário terá acesso a diversas funcionalidades, como dietas, cálculo de jejum, cálculo de imc, etc. | Obrigatória |
| [FT-1.1] | Refeições | O usuário poderá escolher apenas uma entre 2 tipos de refeições, as específicas ou personalizadas. | OR |
| [FT-1.1.1] | Refeições Específicas | O usuário poderá escolher apenas uma entre 3 tipos de dietas específicas. As dietas específicas são constituídas por recomendações médicas e nutricionais universais para problemas já conhecidos. | OR |
| [FT-1.1.1a] | Refeição Diabetes | Refeição específica para diabetes. | OR |
| [FT-1.1.1b] | Refeição Intolerância a Lactose | Refeição específica para intolerantes à lactose. | OR |
| [FT-1.1.1c] | Refeição Intolerância Glúten | Refeição específica para intolerantes a glúten. | OR |
| [FT-1.1.2] | Refeições Personalizadas | O usuário poderá criar sua própria refeição personalizada, de acordo com seus interesses pessoais ou recomendados por um profissional. | OR |
| [FT-1.2] | Consumo de Alimentos | O usuário poderá adicionar os alimentos consumidos diariamente, onde será registrado ao contador de calorias. | OR |
| [FT-1.3] | Jejum | O usuário poderá calcular o tempo de jejum necessário para seus fins. | OR |
| [FT-1.4] | Cálculo IMC | O usuário poderá incluir seus dados e obter o cálculo de IMC em tempo real. | OR |
| [FT-1.4.1] | Contador Calorias | O usuário terá acesso a um contador de calorias, que irá calcular de acordo com o IMC a quantidade de calorias que o usuário deverá consumir, de acordo com seus objetivos e necessidades. | Obrigatória |
| [FT-2] | Controle de Doenças Crônicas | O usuário terá acesso a perfis específicos e dedicados ao controle de doenças crônicas, de acordo com sua necessidade. | Obrigatória |
| [FT-2.1] | Diabetes | Perfil específico para Diabetes. | OR |
| [FT-2.2] | Colesterol Alto | Perfil específico para Colesterol Alto. | OR |
| [FT-2.3] | Hipertensão | Perfil específico para Hipertensão. | OR |
| [FT-3] | Exercícios | O usuário terá acesso a uma aba de exercícios com 2 funcionalidades. | Opcional |
| [FT-3.1] | Rotina de Exercícios | O usuário poderá criar uma rotina de exercícios personalizada, onde o mesmo poderá selecionar o que realizou. | Obrigatória |
| [FT-3.2] | Guias | O usuário terá acesso a guias sobre tipos de , como realizá-los, etc. | Opcional |
| [FT-4] | Geração de Relatórios | O usuário poderá gerar relatórios sobre todo seu perfil na aplicação. | Opcional |
| [FT-4.1] | Exportação | O usuário poderá exportar esses relatórios em arquivos pdf. | Opcional |
| [FT-5] | Guia Informativa | O usuário terá acesso a guias diversos da área da saúde, como dicas de saúde, prevenções, etc. | Opcional |

