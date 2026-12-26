# Gerador de Chamados Zabbix - CMT

Cole o alerta do Zabbix e copie a descrição do chamado já formatada.

**Abrir o app:** https://victorg-ferreira.github.io/gerador-chamados-zabbix/

É um único arquivo (`index.html`). Não precisa instalar nada.

## Como usar

1. Abra o link da página (ou baixe o `index.html` e dê dois cliques).
2. Na primeira vez, preencha **Seu nome**. Ele fica salvo no seu navegador.
3. Cole o texto cru do Zabbix (por exemplo, a tela Trigger details / Event details) e confira o chamado montado ao lado. Se precisar, corrija em **Ajustar dados e SLA**.
4. Clique em **Copiar texto** e cole no chamado.
5. Para o próximo alerta, clique em **Limpar / Novo chamado**.

O que faltar aparece destacado na pré-visualização. SLA e ID do evento só entram no texto quando preenchidos. A data com barras é lida como dia/mês/ano.

## Privacidade

Os alertas são processados no próprio navegador e não são enviados para lugar nenhum. Só nome, equipe e saudação ficam salvos, no navegador de cada pessoa.

Este repositório é público. Não coloque nele alertas, IPs ou nomes de hosts reais.

## Mudar o texto padrão

No `index.html`, edite o bloco **TEXTO PADRÃO**, no começo do script. Quem usa pelo link recebe a mudança ao recarregar a página.
