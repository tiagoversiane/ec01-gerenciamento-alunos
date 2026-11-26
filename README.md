![Gerenciamento de alunos — estudo de JavaScript](assets/banner.svg)

# Gerenciamento de alunos

Aplicação web para cadastrar alunos, acompanhar notas e consultar relatórios acadêmicos. Um estudo de JavaScript com orientação a objetos, manipulação do DOM e uma interface em Bootstrap 5.

**[Experimentar a demonstração →](https://tiagoversiane.github.io/ec01-gerenciamento-alunos/)** · [Executar localmente](#executar-localmente) · [Conceitos aplicados](#conceitos-aplicados)

![Interface real de gerenciamento de alunos, com dados fictícios de demonstração](docs/interface.png)

<details>
<summary>Ver a interface no celular</summary>

<p align="center"><img src="docs/interface-mobile.png" alt="Interface no celular com dados fictícios de demonstração" width="320" /></p>

</details>

## Funcionalidades

- Cadastrar, listar, editar e excluir alunos.
- Registrar nome, idade, curso e nota final.
- Identificar alunos aprovados com nota final maior ou igual a **7**.
- Consultar a média das notas e a média das idades.
- Ordenar nomes alfabeticamente em português do Brasil.
- Contar alunos por curso: JavaScript, Python e Java.
- Validar campos com HTML5 e feedback visual do Bootstrap.

## Conceitos aplicados

A classe `Aluno` reúne os dados e o critério de aprovação. O arquivo `app.js` coordena o cadastro, os relatórios e os eventos da interface.

Os métodos `map`, `filter`, `reduce` e `sort` transformam, selecionam, agregam e ordenam os registros. Os textos são inseridos no DOM com `textContent`.

Os cinco relatórios são atualizados quando os cadastros mudam: aprovados, média das notas, média das idades, nomes em ordem alfabética e quantidade por curso.

| Tecnologia | Uso |
| :--- | :--- |
| HTML5 | Estrutura e validação do formulário |
| Bootstrap 5 | Componentes e estilos, carregados por CDN |
| JavaScript | Modelo, eventos, cadastros e relatórios |
| Docker e Nginx | Ambiente opcional para servir os arquivos estáticos |

## Executar localmente

```bash
git clone https://github.com/tiagoversiane/ec01-gerenciamento-alunos.git
cd ec01-gerenciamento-alunos
```

Escolha uma das opções abaixo. Não é necessário instalar dependências JavaScript.

### Com Docker

Com Docker e Docker Compose instalados e em execução:

```bash
docker compose up --build
```

Abra **[http://localhost:8080](http://localhost:8080)**.

O Nginx serve a pasta `src`, montada pelo Compose como volume somente para leitura. Para encerrar, pressione `Ctrl+C` e execute `docker compose down`.

### Com Python 3

Na raiz do projeto:

```bash
python -m http.server 8080 --directory src
```

Abra **[http://localhost:8080](http://localhost:8080)**. Use `Ctrl+C` para encerrar.

Utilize um navegador atualizado e acesso à internet para carregar os recursos visuais externos.

## Estrutura

```text
ec01-gerenciamento-alunos/
├── .github/workflows/   # Publicação da demonstração no GitHub Pages
├── assets/banner.svg   # Identidade visual do repositório
├── docs/interface.png  # Captura da interface
├── src/
│   ├── index.html
│   └── js/
│       ├── Aluno.js
│       └── app.js
├── Dockerfile
├── docker-compose.yml
└── README.md
```

## Escopo

Projeto acadêmico com registros em um array na memória do navegador. **Recarregar a página apaga os cadastros.** A aplicação não possui backend nem banco de dados; o Docker serve os arquivos estáticos e não adiciona persistência.

A demonstração online usa o mesmo código da pasta `src`. A publicação é atualizada pelo GitHub Actions quando essa pasta muda.

---

Desenvolvido por [Tiago Versiane](https://github.com/tiagoversiane) · [Conheça os outros projetos](https://github.com/tiagoversiane#estudos-de-javascript)
