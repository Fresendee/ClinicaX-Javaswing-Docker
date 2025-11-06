# Correção da Versão do Java

## Problema Identificado

**Erro:**
```
[javac] error: invalid target release: 24
```

**Causa:**
O projeto estava configurado para compilar com **Java 24** (que ainda não foi lançado), mas a imagem Docker usa **Java 21 LTS**.

## Solução Aplicada

Ajustadas as configurações do projeto no arquivo `nbproject/project.properties`:

```properties
# ANTES:
javac.source=24
javac.target=24

# DEPOIS:
javac.source=21
javac.target=21
```

## Compatibilidade

**Java 21** é uma versão **LTS (Long Term Support)** e é totalmente compatível com o código Java moderno. As principais características incluem:

- **Virtual Threads** (Project Loom)
- **Pattern Matching** para switch
- **Record Patterns**
- **Sequenced Collections**
- E todas as features do Java 8, 11 e 17

## Versões Disponíveis no Docker

Se você precisar de uma versão específica do Java, pode alterar a imagem base no `Dockerfile`:

### Java 8 (LTS)
```dockerfile
FROM eclipse-temurin:8-jdk-jammy
```
Configurar no `project.properties`:
```properties
javac.source=8
javac.target=8
```

### Java 11 (LTS)
```dockerfile
FROM eclipse-temurin:11-jdk-jammy
```
Configurar no `project.properties`:
```properties
javac.source=11
javac.target=11
```

### Java 17 (LTS)
```dockerfile
FROM eclipse-temurin:17-jdk-jammy
```
Configurar no `project.properties`:
```properties
javac.source=17
javac.target=17
```

### Java 21 (LTS) - Atual
```dockerfile
FROM eclipse-temurin:21-jdk-jammy
```
Configurar no `project.properties`:
```properties
javac.source=21
javac.target=21
```

### Java 23 (Mais recente, não-LTS)
```dockerfile
FROM eclipse-temurin:23-jdk-jammy
```
Configurar no `project.properties`:
```properties
javac.source=23
javac.target=23
```

## Observações Importantes

1. **Java 24 ainda não foi lançado** - A versão mais recente disponível é Java 23
2. **Versões LTS são recomendadas** para produção (8, 11, 17, 21)
3. **Compatibilidade retroativa** - Código compilado com versões antigas funciona em versões mais novas
4. **Swing é suportado** em todas as versões do Java, incluindo as mais recentes

## Testando a Correção

Após aplicar esta correção, execute:

```bash
docker compose up --build
```

O projeto agora deve compilar com sucesso usando Java 21.

## Verificando a Versão do Java no Container

Para verificar qual versão do Java está sendo usada:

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

**Data da correção:** Novembro 2025  
**Versão do Java:** 21 LTS  
**Imagem Docker:** eclipse-temurin:21-jdk-jammy
