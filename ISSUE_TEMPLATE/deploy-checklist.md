---
name: "🚀 Checklist de Deploy"
about: Checklist para ser seguido antes de cada deploy
title: "Deploy - (data)"
labels: ["deploy"]
assignees: []
---

# 🚀 Checklist de Deploy

1. [ ] Verificar o que vai subir no Monday
2. [ ] Criar a branch a partir da `main` com nome `deploy-(data)`
3. [ ] Fazer o merge de todas as branches que vão subir nesta branch
4. [ ] Fazer o merge local na branch `main` e realizar testes básicos no core da aplicação (envio e recebimento de mensagens, rodar no docker)
5. [ ] Fazer o merge da branch `deploy` na branch `main` remota
6. [ ] Verificar o namespace no K8S
7. [ ] Verificar quais repositórios serão atualizados
8. [ ] Setar apenas os repositórios que serão atualizados
9. [ ] Rodar o comando de update no primeiro namespace: `cyborg`
10. [ ] Verificar se tudo está ok no namespace do `cyborg`
11. [ ] Se tudo estiver ok, rodar nos outros namespaces: `Apps 14, 13, 12, 11`
12. [ ] Em caso de erro no primeiro update no `cyborg`, realizar o rollback das atualizações
