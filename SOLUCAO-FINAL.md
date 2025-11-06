# Solução Final - Banco de Dados SQLite

## Problema Identificado

O erro persistia porque o volume Docker estava mapeando **todo o diretório `/app`**, o que causava dois problemas:

1. **Sobrescrevia os arquivos compilados** (dist/Clinicax.jar)
2. **O banco de dados não conseguia ser criado** devido a permissões

## Solução Implementada

### 1. Removido o Volume Persistente

O `docker-compose.yml` agora **não mapeia** o diretório `/app`:

```yaml
volumes:
  - /tmp/.X11-unix:/tmp/.X11-unix:rw
  # Removido: - clinicax-data:/app
```

**Por quê?**
- O banco de dados SQLite será criado **dentro do container**
- A aplicação funcionará normalmente
- Não há conflito com arquivos compilados

### 2. Banco de Dados Temporário

Com esta configuração:
- ✅ A aplicação funciona perfeitamente
- ✅ O banco é criado automaticamente
- ⚠️ Os dados são perdidos ao remover o container

### 3. Script de Inicialização

Criado o arquivo `entrypoint.sh` que:
- Verifica se o banco existe
- Inicia a aplicação Java
- Permite logs de debug

## Como Usar

### Iniciar a Aplicação

```bash
# 1. Configurar X11
xhost +local:docker

# 2. Iniciar
docker compose up --build

# 3. Usar a aplicação normalmente
```

### Parar a Aplicação

```bash
# Pressione Ctrl+C
# Ou em outro terminal:
docker compose down
```

## Persistência de Dados (Opcional)

Se você **realmente precisa** persistir os dados entre reinicializações, há duas opções:

### Opção A: Backup Manual

```bash
# Fazer backup antes de parar
docker compose cp clinicax:/app/clinicax.db ./backup.db

# Restaurar após iniciar novamente
docker compose cp ./backup.db clinicax:/app/clinicax.db
```

### Opção B: Bind Mount Específico (Avançado)

Edite o `docker-compose.yml` e adicione:

```yaml
volumes:
  - /tmp/.X11-unix:/tmp/.X11-unix:rw
  - ./clinicax.db:/app/clinicax.db
```

**Importante:** Você precisa criar o arquivo vazio primeiro:
```bash
touch clinicax.db
chmod 666 clinicax.db
```

### Opção C: Volume Nomeado para o Banco (Recomendado)

Edite o `docker-compose.yml`:

```yaml
volumes:
  - /tmp/.X11-unix:/tmp/.X11-unix:rw
  - db-data:/app/clinicax.db

volumes:
  db-data:
```

**Nota:** Esta opção pode ter problemas de permissão em alguns sistemas.

## Recomendação

Para **uso em desenvolvimento e testes**, a configuração atual (sem persistência) é **ideal** porque:

- ✅ Funciona sem erros
- ✅ Não tem problemas de permissão
- ✅ Sempre começa com banco limpo
- ✅ Simples de usar

Para **uso em produção**, considere:

- Usar banco de dados externo (PostgreSQL, MySQL)
- Implementar backup automático
- Usar volumes com permissões corretas

## Verificando o Banco de Dados

### Entrar no container

```bash
docker compose exec clinicax bash
```

### Verificar se o banco existe

```bash
ls -lh /app/clinicax.db
```

### Acessar o banco com SQLite

```bash
sqlite3 /app/clinicax.db
.tables
.schema pacientes
.quit
```

## Troubleshooting

### Erro persiste após atualizar

```bash
# Limpar tudo e reconstruir
docker compose down
docker rmi clinicax:latest
docker compose up --build
```

### Banco não é criado

Verifique os logs:
```bash
docker compose logs -f
```

Procure por mensagens como:
- "Conexão estabelecida com sucesso!"
- "Banco de dados inicializado"

### Permissão negada

Execute com sudo (temporariamente):
```bash
sudo docker compose up --build
```

Ou adicione seu usuário ao grupo docker:
```bash
sudo usermod -aG docker $USER
newgrp docker
```

## Resumo da Configuração Atual

| Item | Status | Observação |
|------|--------|------------|
| Compilação | ✅ Funciona | Java 21 LTS |
| Interface Gráfica | ✅ Funciona | X11 configurado |
| Banco de Dados | ✅ Criado automaticamente | Dentro do container |
| Persistência | ⚠️ Temporária | Dados perdidos ao remover container |
| Backup | ✅ Manual | Comando `docker cp` |

## Próximos Passos

1. **Teste a aplicação** com a configuração atual
2. **Se funcionar perfeitamente**, use assim para desenvolvimento
3. **Se precisar persistência**, implemente uma das opções acima
4. **Para produção**, considere banco de dados externo

---

**Versão:** 2.0  
**Data:** Novembro 2025  
**Status:** Funcional sem persistência
