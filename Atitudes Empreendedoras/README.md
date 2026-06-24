# Atitudes Empreendedoras

Esta pasta armazena as imagens e recursos visuais usados no plano de curso "Atitudes Empreendedoras" dentro do repositório CEAD.

Conteúdo:
- Imagens do curso (PNG, JPG, SVG, GIF)
- Materiais gráficos e placeholders

Convenções de nomeação recomendadas:
- use nomes claros e sem espaços: `modulo1_intro.png`, `atividade_aval1.jpg`
- inclua o tamanho ou a finalidade quando pertinente: `logo_200x200.png`, `thumbnail_mod1.jpg`

Como adicionar imagens (recomendado para imagens grandes ou muitas imagens):
1. Instale e configure Git LFS localmente (ver abaixo).
2. Configure quais tipos de arquivo serão geridos pelo LFS (ex.: `git lfs track "Atitudes Empreendedoras/*.png"`).
3. Adicione o arquivo .gitattributes (já incluído nesta pasta) ao commit: `git add Atitudes\ Empreendedoras/.gitattributes`.
4. Adicione a(s) imagem(ns): `git add Atitudes\ Empreendedoras/nome-da-imagem.png`.
5. Commit e push: `git commit -m "Adicionar imagens do módulo X"` e depois `git push`.

Observações sobre público/privacidade:
- O repositório CEAD é público — certifique-se de que as imagens não contenham dados pessoais sensíveis.

Se quiser, posso também:
- adicionar uma imagem de exemplo (placeholder) na pasta;
- renomear a pasta para um slug sem espaços (ex.: `Atitudes-Empreendedoras`);
- criar uma branch específica para trabalhar com as imagens.
