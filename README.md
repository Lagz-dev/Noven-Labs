# Noven Labs

Landing page responsiva para a apresentação da Noven Labs, desenvolvida em HTML, CSS e JavaScript.

O projeto foi criado como uma prática de desenvolvimento web com foco em landing pages, identidade visual, navegação responsiva, animações, acessibilidade básica e componentes interativos.

**Projeto em versão estática:** o código atual utiliza Tailwind CSS via CDN e não possui backend, banco de dados, autenticação ou integração ativa com uma API de IA.

## Demonstração

- Site publicado: https://noven-labs.vercel.app
- Repositório: https://github.com/Lagz-dev/Noven-Labs

## Funcionalidades

- Layout responsivo para desktop e dispositivos móveis
- Menu de navegação adaptado para telas menores
- Animações de entrada com Intersection Observer
- FAQ interativo
- Formulário visual que gera uma mensagem para o WhatsApp
- Assistente virtual com respostas locais pré-definidas
- Seções para apresentação de serviços, processo e contato
- Metatags para descrição e palavras-chave da página

## Tecnologias utilizadas

- HTML5
- CSS3
- JavaScript
- Tailwind CSS via CDN
- Google Fonts
- Vercel para hospedagem

## Como executar

O projeto não exige instalação de dependências ou servidor backend.

```bash
git clone https://github.com/Lagz-dev/Noven-Labs.git
cd Noven-Labs
```

Abra o arquivo `index.html` diretamente no navegador ou utilize uma extensão de servidor local, como Live Server no VS Code.

## Estrutura

```text
Noven-Labs/
├── index.html       # Estrutura, estilos e scripts da página
└── IMG/             # Identidade visual e ícones utilizados no site
```

## Status do projeto

O projeto está em fase de estudo e evolução. A interface está publicada e funcional como página estática. Algumas melhorias planejadas ainda dependem de implementação e de decisões técnicas.

### Limitações atuais

- Não possui backend
- Não possui banco de dados
- Não processa ou salva os dados enviados pelo formulário no servidor
- O chatbot usa respostas locais, não a API do Gemini
- As métricas e depoimentos apresentados no conteúdo comercial são exemplos de texto do site e não foram validados como resultados reais
- Tailwind CSS depende do CDN, sem compilação local
- Não há testes automatizados configurados

## Próximos passos

- Conectar o chatbot a um backend seguro
- Validar e corrigir textos comerciais não comprovados
- Mover estilos e scripts para arquivos separados
- Substituir ou estabelecer uma versão estável de Tailwind CSS para produção
- Adicionar formulário com backend ou serviço externo seguro
- Melhorar SEO técnico e metadados sociais
- Adicionar testes de layout e comportamento
- Criar screenshots reais para futuras demonstrações

## Aprendizados

Neste projeto, pratiquei:

- Estrutura semântica em HTML
- Construção de interfaces responsivas
- Uso de CSS e Tailwind CSS
- Navegação entre seções e menu mobile
- Animações com JavaScript
- Manipulação do DOM e eventos
- Organização visual de uma landing page
- Publicação de uma página estática na Vercel

## Observações

Este repositório integra meu processo de aprendizagem em desenvolvimento web. Os conteúdos da página representam uma proposta de apresentação da marca; este README descreve apenas funcionalidades verificáveis no código.
