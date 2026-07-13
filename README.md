# Projeto 50·50·100·100

Aplicativo estático e offline para registrar cada treino e gerar automaticamente a sessão do dia seguinte.

## O que o sistema faz

- Cadastro dos máximos técnicos atuais.
- Dois protocolos: preparação e execução.
- Ciclo adaptativo:
  - A — força relativa;
  - B — EMOM full body;
  - C — série longa + apoio;
  - R — recuperação e técnica.
- Uso controlado de elásticos.
- Progressão somente após duas sessões de qualidade.
- Redução automática quando há dor, técnica ruim ou baixa conclusão.
- Histórico, progresso, backup e restauração.
- Funciona offline após a primeira abertura quando instalado como PWA.

## Uso imediato no computador

Abra `index.html` no navegador. Os dados serão salvos localmente nesse navegador.

## Publicação mais simples: Netlify

1. Acesse o Netlify e faça login.
2. Abra a área de implantação manual.
3. Arraste a pasta descompactada inteira para a área de publicação.
4. Após receber o endereço HTTPS, abra-o no celular.
5. No iPhone/iPad: Safari → Compartilhar → Adicionar à Tela de Início.

## Alternativa: GitHub Pages

1. Crie um repositório.
2. Envie todos os arquivos desta pasta para a raiz.
3. Ative Pages nas configurações do repositório.
4. Abra o endereço publicado e instale na tela inicial.

## Backup

Os dados ficam em `localStorage`, portanto pertencem ao navegador e ao aparelho usados. No menu Configurações, exporte um backup JSON periodicamente e importe-o em outro aparelho quando necessário.

## Observação importante

Este aplicativo organiza carga e volume, mas não diagnostica lesões. Dor aguda ou persistente exige interrupção e avaliação por profissional habilitado.
