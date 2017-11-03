## FAQ : Fábrica de Tutoriais do [Fórum dos Fóruns](http://ajuda.forumeiros.com/forum)

Este [repositório](https://github.com/Forumeiros/Factory) tem como finalidade servir como Fábrica de Tutoriais para o [Fórum dos Fóruns](http://ajuda.forumeiros.com/forum). Esta documentação explica a forma como novos tutoriais **devem** ser propostos.

O modelo apresentado a seguir é **obrigatório** a fim de organizar e padronizar o ambiente de desenvolvimento neste repositório. Se você tiver dúvidas acerca da postagem de novos tutoriais aqui, por favor, peça ajuda através de um [ticket de ajuda](https://github.com/Forumeiros/Factory/issues/new), ou em qualquer outro canal de comunicação com os moderadores da fábrica.

## Propondo Novos Tutoriais

Para propor um novo tutorial, você deverá criar um novo arquivo no **[diretório de propostas](https://github.com/Forumeiros/Factory/tree/master/propostas)** seguindo o modelo explanado abaixo:

> ![Exemplo de Diretório](https://i.imgur.com/3Gg7JFj.png)

Note que os trechos destacados em vermelhos podem ser alterados, isto é, você deve:

* Trocar ***nome-do-tutorial*** pelo nome do tutorial. Mas lembre-se que **ao invés de espaço, usa-se hífen (`-`)**. Além disso, **não de deve usar acentos e/ou caracteres especiais**, mas somente caracteres em letra maiúscula e de `a` até `z`, podendo também incluir números.
* Trocar `.js` pela extensão do tutorial. Se for `.css`, trocar por `app.css` e assim por diante.

Para criar um diretório como o demonstrado acima — que é um modelo requerido —, deve-se:

### Criar o arquivo principal (`app.extensão`):

Para isso, crie novo arquivo **[aqui](https://github.com/Forumeiros/Factory/tree/master/propostas)** com o nome:

`tutorial-nome-do-tutorial/app.js`

Note que uma barra foi usada para separar o nome do diretório e o arquivo `app.js`. A barra significa que o arquivo é um filho daquele diretório. Logo, com:

`tutorial-nome-do-tutorial/app.js`

Temos uma estrutura como essa:
```html
+ [Novo Diretório] tutorial-nome-do-tutorial
└── +
    └── [Novo Arquivo] app.js
```