# Gerar a documentação

O projeto está configurado para gerar o site Maven e o Javadoc dentro de `docs/`.

## Site descritivo (Maven Site)

Na raiz do projeto, executar:

```bash
mvn clean site
```

O site fica em `docs/` (página inicial: `docs/index.html`).

## Javadoc

Na raiz do projeto, executar:

```bash
mvn javadoc:javadoc
```

A API fica em `docs/apidocs/` (página inicial: `docs/apidocs/index.html`).

## Eclipse

Para gerar o Javadoc pela interface do Eclipse:

1. Selecionar o projeto no *Package Explorer*.
2. Abrir **Project > Generate Javadoc...**.
3. Selecionar os pacotes/classes pretendidos e avançar.
4. Definir o destino como `docs/apidocs`.
5. Concluir a geração.

Depois de gerar os dois conteúdos, adicionar e enviar a pasta `docs` para o GitHub:

```bash
git add docs
git commit -m "Add project site and Javadoc"
git push
```

O GitHub Pages tem de estar ativado nas definições do repositório, com a origem configurada para a branch publicada e a pasta `/docs` (se essa opção estiver disponível). A publicação só fica acessível depois de o GitHub Pages concluir o deployment.
