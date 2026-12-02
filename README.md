# Controle de Sala – Nefrologia

Página web (um único arquivo `index.html`, sem instalação) para montar o controle de sala da hemodiálise:

- **Folha da sala:** 30 máquinas, escolha do paciente em cada uma, intercorrências e observações do dia, rodapé com datas de coleta/desinfecção.
- **Cadastro:** pacientes, antibióticos (com dose padrão) e suplementos, em abas separadas.
- **Antibiótico com intervalo de dias:** a folha mostra se a dose é HOJE ou a data da próxima.
- **Exportar PDF** da folha (A4 paisagem), sem os dados de cadastro.

## Como publicar no GitHub Pages

1. Crie um repositório novo no GitHub (ex.: `controle-sala-nefro`).
2. Envie os arquivos `index.html` e `README.md` para a raiz do repositório.
3. Vá em **Settings → Pages**, em *Build and deployment* escolha **Deploy from a branch**, branch `main` e pasta `/ (root)`, e salve.
4. Em alguns minutos o site fica em `https://SEU-USUARIO.github.io/controle-sala-nefro/`.

## Observações importantes

- Os dados ficam salvos **apenas no navegador** do aparelho (localStorage), por site. Não vão para o GitHub nem para outros aparelhos. Limpar os dados do navegador apaga tudo.
- Se o repositório for público, **qualquer pessoa vê o código, mas não os dados** digitados. Mesmo assim, evite colocar dados reais de pacientes em aparelhos compartilhados e siga as regras de privacidade (LGPD) do seu serviço.
- O PDF usa as bibliotecas jsPDF e jsPDF-AutoTable, carregadas da CDN cdnjs. É preciso internet na primeira abertura.
