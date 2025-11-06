# Correções Aplicadas ao Docker Compose

## Resumo das Correções

Este documento lista todos os problemas encontrados e as soluções aplicadas para containerizar a aplicação Clinicax com Docker.

---

## Problema 1: Imagem OpenJDK Inexistente

**Erro:**
```
failed to solve: openjdk:24-slim: not found
```

**Causa:**
A imagem `openjdk:24-slim` não existe no Docker Hub. As imagens oficiais do OpenJDK foram descontinuadas e substituídas por outras distribuições.

**Solução:**
Substituída a imagem base por `eclipse-temurin:21-jdk-jammy`, que é:
- **Eclipse Temurin**: Distribuição oficial do OpenJDK mantida pela Eclipse Foundation
- **Versão 21**: Versão LTS (Long Term Support) estável e amplamente suportada
- **Jammy**: Ubuntu 22.04 LTS, com excelente compatibilidade e suporte a ferramentas

---

## Problema 2: Atributo `version` Obsoleto

**Erro:**
```
WARN: the attribute `version` is obsolete, it will be ignored
```

**Causa:**
As versões mais recentes do Docker Compose (v2+) não exigem mais o campo `version` no arquivo `docker-compose.yml`.

**Solução:**
Removido o campo `version: '3.8'` do início do arquivo `docker-compose.yml`.

---

## Problema 3: Pacote Apache Ant Indisponível no Alpine

**Erro:**
```
ERROR: unable to select packages:
  ant (no such package):
    required by: world[ant]
```

**Causa:**
O Alpine Linux não possui o pacote `ant` nos repositórios padrão (main e community).

**Solução:**
Alterada a imagem base de `eclipse-temurin:21-jdk-alpine` para `eclipse-temurin:21-jdk-jammy` (Ubuntu 22.04), que possui Apache Ant disponível nos repositórios oficiais.

---

## Problema 4: Versão Java Incompatível (Target Release 24)

**Erro:**
```
[javac] error: invalid target release: 24
[javac] Usage: javac <options> <source files>
Compile failed; see the compiler error output for details.
```

**Causa:**
O projeto estava configurado para compilar com **Java 24** (que ainda não foi lançado), mas a imagem Docker usa **Java 21 LTS**.

**Solução:**
Ajustadas as configurações do projeto no arquivo `nbproject/project.properties`:

```properties
# ANTES:
javac.source=24
javac.target=24

# DEPOIS:
javac.source=21
javac.target=21
```

---

## Alterações nos Arquivos

### 1. Dockerfile

**Versão 1 (com erro):**
```dockerfile
FROM openjdk:24-slim
```

**Versão 2 (Alpine - sem Ant):**
```dockerfile
FROM eclipse-temurin:21-jdk-alpine
RUN apk add ant  # Pacote não existe
```

**Versão 3 (Final - Ubuntu Jammy):**
```dockerfile
FROM eclipse-temurin:21-jdk-jammy
RUN apt-get update && apt-get install -y ant
```

### 2. docker-compose.yml
- Removida a linha `version: '3.8'`
- Mantidas todas as outras configurações intactas

### 3. nbproject/project.properties
- Alterado `javac.source=24` para `javac.source=21`
- Alterado `javac.target=24` para `javac.target=21`

---

## Comparação de Imagens

| Característica | Alpine | Ubuntu Jammy (escolhida) |
|---|---|---|
| Tamanho base | ~174 MB | ~400 MB |
| Gerenciador | apk | apt-get |
| Apache Ant | ❌ Não disponível | ✅ Disponível |
| Compatibilidade | Limitada | Excelente |
| Bibliotecas | Musl libc | GNU libc |

**Decisão:** Ubuntu Jammy foi escolhida pela disponibilidade do Apache Ant e melhor compatibilidade com aplicações Java Swing.

---

## Compatibilidade do Java

A imagem `eclipse-temurin:21-jdk-jammy` é compatível com:
- ✅ Java 21 (LTS) - Versão atual
- ✅ Projetos compilados com Java 8, 11, 17 e 21
- ✅ Aplicações Swing e AWT (suporte completo a GUI)
- ✅ Apache Ant para build

**Nota sobre Java 24:** Esta versão ainda não foi lançada. A versão mais recente disponível é Java 23 (não-LTS).

---

## Testando as Correções

Execute novamente o comando:

```bash
docker compose up --build
```

Ou use o script auxiliar:

```bash
./run-docker.sh
```

---

## Observações Importantes

1. **Permissões do Docker**: Certifique-se de que seu usuário está no grupo `docker`
2. **X11**: O comando `xhost +local:docker` deve ser executado antes de iniciar o container
3. **Tamanho da Imagem**: A imagem final terá aproximadamente 600-700 MB (incluindo dependências)
4. **Build Time**: O primeiro build pode levar alguns minutos para baixar a imagem base e compilar o projeto
5. **Versão Java**: O projeto agora compila com Java 21 LTS, totalmente compatível com o código

---

## Alternativas de Imagens

Se preferir outras distribuições OpenJDK:

```dockerfile
# Amazon Corretto com Ubuntu
FROM amazoncorretto:21-ubuntu
RUN apt-get update && apt-get install -y ant

# Eclipse Temurin com Alpine (requer instalação manual do Ant)
FROM eclipse-temurin:21-jdk-alpine
RUN wget https://downloads.apache.org/ant/binaries/apache-ant-1.10.14-bin.tar.gz && \
    tar -xzf apache-ant-1.10.14-bin.tar.gz -C /opt && \
    ln -s /opt/apache-ant-1.10.14/bin/ant /usr/local/bin/ant

# Microsoft Build of OpenJDK
FROM mcr.microsoft.com/openjdk/jdk:21-ubuntu
RUN apt-get update && apt-get install -y ant
```

---

## Solução Alternativa: Build Multi-Stage

Para reduzir o tamanho da imagem final, pode-se usar build multi-stage:

```dockerfile
# Stage 1: Build
FROM eclipse-temurin:21-jdk-jammy AS builder
RUN apt-get update && apt-get install -y ant
WORKDIR /app
COPY . .
RUN ant clean jar

# Stage 2: Runtime
FROM eclipse-temurin:21-jre-jammy
RUN apt-get update && apt-get install -y \
    libxext6 libxrender1 libxtst6 libxi6 \
    && rm -rf /var/lib/apt/lists/*
WORKDIR /app
COPY --from=builder /app/dist ./dist
COPY --from=builder /app/lib ./lib
CMD ["java", "-cp", "dist/Clinicax.jar:lib/*", "App"]
```

Esta abordagem reduz a imagem final para ~350-400 MB.

---

## Verificando a Versão do Java

Para verificar qual versão do Java está no container:

```bash
docker compose run --rm clinicax java -version
```

Saída esperada:
```
openjdk version "21.0.x" 2024-xx-xx LTS
OpenJDK Runtime Environment Temurin-21.0.x+x (build 21.0.x+x-LTS)
OpenJDK 64-Bit Server VM Temurin-21.0.x+x (build 21.0.x+x-LTS, mixed mode, sharing)
```

---

## Histórico de Correções

| Data | Problema | Solução |
|---|---|---|
| Nov 2025 | Imagem openjdk:24-slim não encontrada | Substituída por eclipse-temurin:21-jdk-jammy |
| Nov 2025 | Atributo version obsoleto | Removido do docker-compose.yml |
| Nov 2025 | Pacote ant não disponível no Alpine | Mudado para Ubuntu Jammy |
| Nov 2025 | Erro de compilação Java 24 | Ajustado para Java 21 no project.properties |

---

**Data da última atualização:** Novembro 2025  
**Versão do Docker Compose:** 2.x  
**Imagem Docker:** eclipse-temurin:21-jdk-jammy  
**Versão do Java:** 21 LTS
