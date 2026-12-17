# InfraMaps

Sistema web para gestão e georreferenciamento de ativos de infraestrutura.

O InfraMaps permite cadastrar, editar, visualizar e importar ativos em mapa interativo, gerenciar fotografias e documentos, consultar imagens de satélite e acompanhar contratos e operações de campo.

## Aplicação

- `InfraMaps-v5.10.html` — versão de produção atual.

## Como executar

1. Baixe o arquivo HTML.
2. Abra-o em um navegador moderno (Chrome, Edge ou Firefox).
3. Mantenha conexão com a internet para carregar mapas e serviços externos.

Não é necessária instalação ou servidor local para o uso básico.

## Tecnologias e serviços

- HTML, CSS e JavaScript.
- [Leaflet](https://leafletjs.com/) para mapas interativos.
- [Esri Leaflet](https://esri.github.io/esri-leaflet/) e serviços ArcGIS.
- [Geoportal IDE-DF](https://www.ide.df.gov.br/geoportal/) para consulta de dados geoespaciais.
- Armazenamento local do navegador.

## Estrutura

```
.
├── InfraMaps-v5.10.html
└── README.md
```

## Versionamento

O número da versão é mantido no nome do arquivo, no título da página e no cabeçalho da aplicação. O histórico de alterações fica registrado em comentário no HTML.

- Correções de funcionalidades existentes não exigem incremento de versão.
- Novas implementações funcionais incrementam a versão sequencialmente.

## Observações

Os dados cadastrados são armazenados localmente no navegador. Faça exportações periódicas para manter cópias de segurança e transferir os dados entre dispositivos.
