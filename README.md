# EcoAI

Site bilíngue sobre o uso de inteligência artificial em questões ambientais. Os textos abordam temas como previsão do clima, eficiência energética, agricultura de precisão e construção sustentável.

[Visitar o EcoAI](https://ecoai.vercel.app) · [Conteúdo sobre sustentabilidade](src/app/sustainability/page.js) · [Equipe](src/app/about/page.js)

## Como o site foi feito

O projeto usa Next.js 14, React e Tailwind CSS. Os textos e as imagens ficam no repositório. O [seletor de idioma](src/components/language/LanguageSwitcher.js) permite alternar entre português e inglês. O [contexto de idioma](src/components/language/LanguageContext.js) guarda a escolha em um cookie para a próxima visita.

Os [textos da página inicial](src/content) ficam separados dos componentes que os exibem. A [seção de sustentabilidade](src/components/sustainability) reúne os artigos e as referências, incluindo o roteiro do ICEF sobre IA e mitigação climática e o trabalho de Kaack e colaboradores.

## Executar localmente

Use Node.js 22 e npm. A interface funciona sem configurar banco de dados ou servidor de API separado.

```sh
git clone https://github.com/LucasMKS/EcoAI.git
cd EcoAI
npm ci
npm run dev
```

Abra [localhost:3000](http://localhost:3000). Para conferir a troca de idioma, selecione português, navegue até a página de sustentabilidade e recarregue a aba.

Para executar o build de produção, rode `npm run build` e depois `npm start`.

## Créditos

Lucas Marques da Silva desenvolveu o site. Gabriel Galdiano fez a pesquisa e preparou o conteúdo.

[Contato](mailto:lucas.mar18ques@gmail.com) · [Licença MIT](https://choosealicense.com/licenses/mit/)
