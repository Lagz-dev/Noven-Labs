# Noven Labs

Landing page estática e responsiva para apresentar a marca Noven Labs. Este repositório também registra meu processo de aprendizagem em desenvolvimento web.

> **Status:** projeto de estudo publicado como página estática. A interface e as interações locais estão implementadas; não há backend, banco de dados, autenticação nem integração ativa com uma API de IA.

## Demonstração

- **Site publicado:** https://noven-labs.vercel.app
- **Repositório:** https://github.com/Lagz-dev/Noven-Labs

## O que está implementado

- Layout responsivo para desktop e dispositivos móveis
- Navegação por seções e menu adaptado para telas menores
- Animações de entrada com Intersection Observer
- FAQ interativo
- Formulário visual que prepara uma mensagem para o WhatsApp; os dados não são enviados nem armazenados por um backend
- Assistente de interface com respostas locais pré-definidas; não usa Gemini ou outra API de IA
- Seções de apresentação, processo e contato
- Metadados básicos da página

## Tecnologias e serviços utilizados atualmente

- HTML5, CSS3 e JavaScript
- Tailwind CSS carregado via CDN
- Google Fonts
- Vercel para hospedagem da demonstração

## Execução local

Não é necessário instalar dependências nem configurar variáveis de ambiente.

```bash
git clone https://github.com/Lagz-dev/Noven-Labs.git
cd Noven-Labs
```

Abra `index.html` no navegador ou sirva a pasta com uma ferramenta local, por exemplo, Live Server no VS Code.

## Estrutura principal

```text
Noven-Labs/
├── index.html       # Estrutura, estilos e scripts da página
├── IMG/             # Identidade visual e ícones
├── docs/            # Documentação de screenshots
├── .env.example     # Nota: atualmente não há variáveis necessárias
└── .gitignore
```

## Status e limitações

O projeto está em fase de estudo e evolução. A demonstração publicada corresponde à versão estática do site.

- Não há backend, banco de dados ou autenticação.
- O formulário não processa nem salva dados no servidor; ele apenas prepara uma mensagem para o WhatsApp.
- O assistente responde com conteúdo local predefinido. A integração com uma API de IA ainda não foi implementada.
- Não há testes automatizados configurados.
- O Tailwind CSS é carregado por CDN; não há compilação local.
- Textos comerciais, métricas e elementos que pareçam depoimentos exibidos na página são conteúdo demonstrativo e não devem ser interpretados como resultados, clientes ou avaliações reais.

## Planejado para versões futuras

Estes itens são possibilidades planejadas, não recursos concluídos:

- Avaliar e, se apropriado, conectar o assistente a uma API por meio de um backend seguro
- Implementar um fluxo de contato com backend ou serviço externo seguro
- Separar estilos e scripts em arquivos próprios
- Avaliar uma configuração de build para CSS e estabelecer versões de dependências
- Melhorar metadados sociais e SEO técnico
- Adicionar testes de layout e comportamento
- Capturar screenshots reais da interface

Nenhum segredo de API deve ser incluído no JavaScript enviado ao navegador.

## Aprendizados praticados

- Estruturação de páginas com HTML
- Criação de interfaces responsivas com CSS e Tailwind CSS
- Navegação entre seções e menu mobile
- Animações, manipulação do DOM e eventos em JavaScript
- Organização visual de uma landing page
- Publicação de uma página estática na Vercel

Este README descreve o estado do código no repositório. A integração com chatbot/API permanece pendente.
