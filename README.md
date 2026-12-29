# DeFi Station Sows Calc

Calculadora HTML autocontida para comparar metas de valorização em criptoativos com rendimentos de referência de RDB/CDI.

## Uso

Abra `index.html` diretamente no navegador para usar a calculadora. Para instalar como PWA e usar offline, publique o repositório pelo GitHub Pages e abra o site uma primeira vez com conexão. O navegador poderá oferecer **Instalar aplicativo** (ou a opção equivalente no menu do navegador). Depois que o app shell for armazenado, a calculadora abre sem conexão.

Não há dependências, build, backend ou API. Os cálculos acontecem localmente no navegador.

## Recursos

- Calcula a valorização percentual necessária para atingir uma meta de lucro em reais, incluindo custos estimados.
- Mostra uma tabela rápida para uma meta de R$ 22 em diferentes capitais.
- Compara uma meta de múltiplos do rendimento diário observado no RDB com uma valorização hipotética de cripto.
- Simula cenários de alta, queda e recuperação após uma perda.
- Layout responsivo para celular e desktop.
- PWA instalável, com manifesto, ícone e service worker.
- Cache local do app shell para reabertura offline após a primeira visita online.

## Premissas e limites

- O rendimento diário do RDB é um valor manual informado pela pessoa usuária, não uma cotação automática do CDI nem uma promessa de rendimento.
- O comparador usa dias úteis informados. Não presume que o rendimento seja perdido no fim de semana.
- Taxas e custos podem ser informados no cálculo da meta; tributos, IOF e IR não são calculados automaticamente.
- A calculadora não busca preços de criptoativos e não prevê movimentos do mercado.
- Resultados são estimativas educativas, não recomendações de investimento.

## Offline e atualizações

O service worker mantém em cache a página, o manifesto e o ícone. O cache é atualizado por versão (`CACHE_NAME` em `sw.js`); ao publicar uma atualização, incremente o sufixo da versão para descartar o cache antigo. O primeiro carregamento precisa de internet para instalar o cache.

## Privacidade

Todos os cálculos são locais. Nenhum dado é transmitido ou armazenado em servidor. O cache guarda apenas os arquivos estáticos do aplicativo, não os valores digitados.

## Licença

Consulte a licença do repositório, se aplicável.

## Diagnóstico e instalação no Android

A página inclui um diagnóstico opcional: abra o endereço do app com `?pwa-debug=1` para verificar HTTPS, carregamento do manifesto, resposta e decodificação dos ícones PNG, escopo e Service Worker. O evento de instalação depende também das decisões e critérios do navegador; a ausência do evento não deve ser interpretada isoladamente como prova de erro.

## Domínio e instalação

O manifesto usa caminhos relativos (`./`) para que `id`, `start_url`, `scope` e ícones acompanhem a origem em que este aplicativo for publicado, inclusive em subpastas de domínios personalizados. Para instalação PWA, abra a página por HTTPS; HTTP comum não é um contexto seguro e não permite Service Workers.
