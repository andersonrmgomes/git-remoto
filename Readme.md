# 🤝 Atividade Prática: Git Colaborativo e Repositórios Privados

Este roteiro complementa o aprendizado de Git local, focando na **colaboração distribuída** e no **compartilhamento seguro de repositórios privados** no GitHub.

---

### Pré-requisitos

1.  Ter o **Git** instalado.
2.  Ter uma **conta no GitHub** para cada membro da equipe (Membro A, Membro B, etc.).
3.  O Membro A deve ter um projeto local inicializado com `git init` e um *commit* inicial.

---

## 1. Configuração do Repositório Privado (Feito pelo Membro A)

O Membro A é o proprietário e inicia o repositório remoto.

### 🎯 1.1. Criar o Repositório Remoto (GitHub)

1. Acesse o GitHub e crie um **Novo Repositório**.
2. Defina o nome (ex: `projeto-colaborativo-privado`).
3. **MUITO IMPORTANTE:** Selecione a opção **`Private` (Privado)**.
4. ***Não*** marque a opção para adicionar README ou `.gitignore`.

### 🎯 1.2. Conectar o Repositório Local ao Remoto

No seu terminal, dentro da pasta do projeto local:

```bash
# Adicionar o "apelido" (origin) para o repositório remoto
git remote add origin <URL do repositório HTTPS/SSH>

# Enviar a branch local 'main' para o remoto e defini-la para rastreamento futuro
git push -u origin main
```
### 🎯 1.3. Convidar Colaboradores (GitHub)
Para permitir acesso de escrita a outros membros:

1. No GitHub, vá para o repositório.

2. Clique em Settings (Configurações).

3. Na barra lateral, clique em Access > Collaborators (Acesso > Colaboradores).

4. Clique em Add people (Adicionar pessoas) e convide o nome de usuário do Membro B.

5. O Membro B deve aceitar o convite por e-mail.

## 2. Fluxo de Trabalho Colaborativo (Membros A e B)
O fluxo segue o padrão "Feature Branch" com uso de Pull Requests.

### 🎯 2.1. Clonar e Configurar (Feito pelo Membro B)

O Membro B obtém sua cópia local do projeto.

```bash
# Clonar o repositório privado
git clone <URL do repositório HTTPS/SSH>

# Entrar na pasta do projeto
cd <nome-do-repositorio>

# Opcional: Verificar se a branch remota foi rastreada
git branch -r
```
### 🎯 2.2. Desenvolver uma Nova Funcionalidade (Feito pelo Membro B)
O Membro B trabalha em uma branch isolada para a sua tarefa.
```bash
# Criar uma nova branch e alternar para ela
git switch -c feature/nova-funcao-b

# Fazer alterações no código (Exemplo: criando um arquivo)
echo "Nova feature desenvolvida pelo Membro B" > membro_b.txt

# Adicionar e commitar as alterações
git add .
git commit -m "feat: Adiciona arquivo inicial da feature B"

# Enviar a nova branch para o repositório remoto
git push -u origin feature/nova-funcao-b
```

### 🎯 2.3. Revisão de Código com Pull Request (PR)
O Membro B pede para o código ser revisado antes de ser mesclado na ```main```.

* Abrir o Pull Request (PR) (Membro B):

* Acesse o GitHub.

* Navegue até a branch feature/nova-funcao-b.

* Clique em "Compare & Pull Request" (Comparar e Pull Request).

* Adicione título e descrição.

* Defina o Membro A como Reviewer (Revisor).

* Crie o Pull Request (PR).

Revisar e Mesclar (Merge) (Membro A):

* O Membro A revisa o código na aba "Files changed" (Arquivos alterados).

* Após a aprovação, o Membro A clica em "Merge pull request" e "Confirm merge".

### 🎯 2.4. Sincronizar a Branch Principal (Membro B)
O Membro B atualiza sua cópia local da main com as mudanças que acabaram de ser mescladas.

```bash
# 1. Voltar para a branch principal (main)
git switch main

# 2. Puxar as últimas alterações do repositório remoto (incluindo o merge)
# Isso sincroniza a sua branch local 'main' com a 'main' do GitHub
git pull origin main

# 3. (Opcional) Excluir a branch de funcionalidade local, pois ela já foi mesclada
git branch -d feature/nova-funcao-b
```

### 🎯 2.5. Fluxo de Atualização (Feito pelo Membro A)
O Membro A, que fez o merge no GitHub, precisa trazer a atualização para sua máquina local.
```bash
# 1. Garantir que está na branch principal (main)
git switch main

# 2. Puxar as últimas alterações do repositório remoto (o merge feito no GitHub)
git pull origin main

# 3. (Opcional) Excluir a branch de funcionalidade local (se o Membro A também a criou ou se o merge foi feito por ele)
git branch -d feature/nova-funcao-b
```

## 3. Considerações Adicionais e Boas Práticas
💡 3.1. Próxima Funcionalidade: Evitando Conflitos
Sempre comece uma nova tarefa a partir da versão mais recente da main.

**Exemplo de fluxo para uma nova tarefa (Membro A):**
```bash
# 1. Garante que a 'main' está atualizada
git switch main
git pull origin main

# 2. Cria a nova branch a partir da 'main' atualizada
git switch -c feature/melhoria-a

# 3. Desenvolve, adiciona e commita...
# ...

# 4. Envia a nova branch para o remoto
git push -u origin feature/melhoria-a
```
### 💡 3.2. Lidar com Conflitos de Merge
Conflitos ocorrem quando dois colaboradores modificam a mesma linha de um arquivo.

1. O Git avisa: Durante o git merge (ou ao tentar o merge no GitHub), o Git informa sobre os conflitos.

2. Resolva no editor: Abra o arquivo em conflito e edite as marcações (símbolos <<<<<<<, =======, >>>>>>>), decidindo qual versão do código manter.

3. Finalize o Merge:
```bash
# Após resolver as marcações no arquivo
git add <arquivo-com-conflito>
git commit -m "Merge: Resolve conflito do pull request #X"
```

### 💡 3.3. Usando SSH (Alternativa ao HTTPS)
Para evitar digitar a senha/token a cada push ou pull (se não estiver usando um gerenciador de credenciais), configure o SSH.

1. Gere a Chave SSH: Siga a documentação do GitHub.

2. Adicione ao GitHub: Copie a chave pública para as configurações da sua conta.

3. Atualize o Remote (se necessário):

```bash
# Para ver o remote atual (deve ser HTTPS)
git remote -v

# Para mudar para o protocolo SSH
git remote set-url origin git@github.com:<usuario>/<repositorio>.git
```

## 🎉 Conclusão do Roteiro

Você dominou o ciclo completo de desenvolvimento distribuído e colaborativo:

* **Versionamento Seguro:** Utilizando repositórios privados.
* **Colaboração Eficaz:** Através da criação de branches isoladas.
* **Revisão de Código:** Implementando o processo de Pull Request (PR) com aprovação.
* **Sincronização:** Mantendo todos os ambientes locais e remotos atualizados.

**Parabéns!** O conhecimento e a prática com Git e GitHub em ambientes colaborativos são habilidades cruciais para qualquer desenvolvedor.

---

### 📚 Próximos Passos Sugeridos:

* **Rebase:** Aprenda a usar `git rebase` para um histórico de *commits* mais limpo e linear.
* **Tags e Releases:** Use `git tag` no GitHub para marcar versões estáveis (ex: v1.0, v2.1).
* **GitHub Actions:** Explore a automação de CI/CD (Integração e Entrega Contínuas) para testar automaticamente o código após cada *push*.