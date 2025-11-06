# Novas Funcionalidades - Clinicax

## 📋 Resumo das Adições

Foram adicionadas duas novas funcionalidades completas ao sistema Clinicax:

1. **Gerenciamento de Atendimentos**
2. **Gerenciamento de Prontuários Médicos**

---

## 🏥 1. Atendimentos

### Descrição
Sistema completo para registro e acompanhamento de atendimentos médicos realizados na clínica.

### Funcionalidades

#### Registro de Atendimento
- Seleção de paciente e médico
- Tipos de atendimento: Consulta, Retorno, Emergência, Exame
- Registro de motivo do atendimento
- Descrição de sintomas apresentados
- Diagnóstico inicial
- Prescrição médica
- Solicitação de exames
- Status do atendimento (Aguardando, Em Atendimento, Finalizado, Cancelado)
- Valor do atendimento
- Forma de pagamento (Dinheiro, Cartão, Convênio, PIX)
- Marcação de atendimento realizado

#### Operações Disponíveis
- ✅ **Criar** novo atendimento
- ✅ **Visualizar** lista de todos os atendimentos
- ✅ **Editar** atendimentos existentes
- ✅ **Excluir** atendimentos
- ✅ **Buscar** atendimentos por paciente, médico ou status

### Campos do Atendimento

| Campo | Tipo | Descrição |
|-------|------|-----------|
| ID | Integer | Identificador único |
| Paciente | Referência | Paciente atendido |
| Médico | Referência | Médico responsável |
| Data/Hora | DateTime | Momento do atendimento |
| Tipo | String | Tipo de atendimento |
| Motivo | String | Razão da consulta |
| Sintomas | Text | Sintomas relatados |
| Diagnóstico | Text | Diagnóstico inicial |
| Prescrição | Text | Medicamentos prescritos |
| Exames | Text | Exames solicitados |
| Status | String | Status atual |
| Valor | Decimal | Valor cobrado |
| Forma Pagamento | String | Método de pagamento |
| Realizado | Boolean | Se foi realizado |

---

## 📝 2. Prontuários Médicos

### Descrição
Sistema completo de prontuário eletrônico com todas as informações clínicas do paciente.

### Funcionalidades

#### Dados Gerais
- Histórico médico completo (anamnese)
- Histórico familiar de doenças
- Registro de alergias
- Medicamentos em uso contínuo
- Doenças preexistentes
- Cirurgias anteriores
- Hábitos de vida (tabagismo, etilismo, atividade física)

#### Sinais Vitais
- Peso e altura com **cálculo automático de IMC**
- Classificação automática do IMC (Abaixo do peso, Normal, Sobrepeso, Obesidade I, II, III)
- Temperatura corporal
- Pressão arterial
- Frequência cardíaca
- Frequência respiratória

#### Exame e Diagnóstico
- Exame físico detalhado
- Hipótese diagnóstica
- Conduta médica adotada
- Evolução do quadro clínico
- Resultados de exames laboratoriais
- Observações gerais
- Médico responsável pelo prontuário

#### Operações Disponíveis
- ✅ **Criar** novo prontuário
- ✅ **Visualizar** histórico completo do paciente
- ✅ **Editar** prontuários existentes
- ✅ **Excluir** prontuários
- ✅ **Buscar** prontuários por paciente ou atendimento
- ✅ **Calcular IMC** automaticamente

### Interface com Abas

A interface de prontuários é organizada em **4 abas** para melhor usabilidade:

1. **Dados Gerais** - Anamnese e histórico
2. **Sinais Vitais** - Medições e indicadores
3. **Exame e Diagnóstico** - Avaliação médica
4. **Lista de Prontuários** - Visualização de todos os registros

### Campos do Prontuário

| Campo | Tipo | Descrição |
|-------|------|-----------|
| ID | Integer | Identificador único |
| Paciente | Referência | Paciente do prontuário |
| Atendimento | Referência | Atendimento relacionado |
| Data Registro | Date | Data de criação |
| Anamnese | Text | História clínica |
| Histórico Familiar | Text | Doenças na família |
| Alergias | Text | Alergias conhecidas |
| Medicamentos | Text | Medicamentos em uso |
| Doenças Preexistentes | Text | Condições crônicas |
| Cirurgias | Text | Cirurgias realizadas |
| Hábitos | Text | Estilo de vida |
| Pressão Arterial | String | PA sistólica/diastólica |
| Peso | Decimal | Peso em kg |
| Altura | Decimal | Altura em metros |
| IMC | Decimal | Índice de Massa Corporal |
| Temperatura | Decimal | Temperatura em °C |
| Freq. Cardíaca | Integer | Batimentos por minuto |
| Freq. Respiratória | Integer | Respirações por minuto |
| Exame Físico | Text | Descrição do exame |
| Hipótese Diagnóstica | Text | Diagnóstico provável |
| Conduta Médica | Text | Tratamento proposto |
| Evolução | Text | Progresso do paciente |
| Resultados Exames | Text | Laudos laboratoriais |
| Observações | Text | Notas adicionais |
| Médico | String | Nome do médico |

---

## 🗄️ Estrutura do Banco de Dados

### Tabela: atendimentos

```sql
CREATE TABLE atendimentos (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    paciente_id INTEGER NOT NULL,
    medico_id INTEGER NOT NULL,
    data_hora_atendimento TEXT NOT NULL,
    tipo_atendimento TEXT,
    motivo_atendimento TEXT,
    sintomas TEXT,
    diagnostico_inicial TEXT,
    prescricao TEXT,
    exames_solicitados TEXT,
    observacoes TEXT,
    status TEXT DEFAULT 'Aguardando',
    valor_atendimento REAL DEFAULT 0.0,
    forma_pagamento TEXT,
    atendimento_realizado INTEGER DEFAULT 0,
    FOREIGN KEY(paciente_id) REFERENCES pacientes(id),
    FOREIGN KEY(medico_id) REFERENCES medicos(id)
);
```

### Tabela: prontuarios

```sql
CREATE TABLE prontuarios (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    paciente_id INTEGER NOT NULL,
    atendimento_id INTEGER,
    data_registro TEXT NOT NULL,
    anamnese TEXT,
    historico_familiar TEXT,
    alergias TEXT,
    medicamentos_uso TEXT,
    doencas_preexistentes TEXT,
    cirurgias_anteriores TEXT,
    habitos_vida TEXT,
    pressao_arterial TEXT,
    peso REAL DEFAULT 0.0,
    altura REAL DEFAULT 0.0,
    imc REAL DEFAULT 0.0,
    temperatura REAL DEFAULT 0.0,
    frequencia_cardiaca INTEGER DEFAULT 0,
    frequencia_respiratoria INTEGER DEFAULT 0,
    exame_fisico TEXT,
    hipotese_diagnostica TEXT,
    conduta_medica TEXT,
    evolucao TEXT,
    resultados_exames TEXT,
    observacoes_gerais TEXT,
    medico_prontuario TEXT,
    FOREIGN KEY(paciente_id) REFERENCES pacientes(id),
    FOREIGN KEY(atendimento_id) REFERENCES atendimentos(id)
);
```

---

## 📦 Arquivos Adicionados

### Models
- `src/model/Atendimento.java` - Classe de domínio para Atendimento
- `src/model/Prontuario.java` - Classe de domínio para Prontuário

### DAOs
- `src/dao/Atendimentodao.java` - Operações de banco para Atendimentos
- `src/dao/Prontuariodao.java` - Operações de banco para Prontuários

### Views
- `src/view/Atendimentos.java` - Interface gráfica de Atendimentos
- `src/view/Prontuarios.java` - Interface gráfica de Prontuários (com abas)

### Atualizações
- `src/dao/DatabaseInitializer.java` - Adicionadas tabelas de Atendimentos e Prontuários
- `src/App.java` - Adicionados botões no menu principal

---

## 🎨 Interface do Usuário

### Menu Principal
O menu principal foi atualizado com dois novos botões:

- **Gerenciar Atendimentos** (roxo)
- **Gerenciar Prontuários** (verde água)

### Cores e Design
As interfaces seguem o padrão visual do sistema:

- **Atendimentos**: Tema roxo (#9B59B6)
- **Prontuários**: Tema azul (#2980B9)
- Botões coloridos para diferentes ações
- Tabelas com seleção única
- Formulários organizados e intuitivos

---

## 🚀 Como Usar

### Atendimentos

1. No menu principal, clique em **"Gerenciar Atendimentos"**
2. Selecione o paciente e o médico
3. Escolha o tipo de atendimento
4. Preencha os dados clínicos
5. Defina o valor e forma de pagamento
6. Clique em **"Salvar"**

### Prontuários

1. No menu principal, clique em **"Gerenciar Prontuários"**
2. Selecione o paciente
3. Navegue pelas abas para preencher:
   - **Dados Gerais**: Histórico médico
   - **Sinais Vitais**: Medições (use "Calcular IMC")
   - **Exame e Diagnóstico**: Avaliação médica
4. Clique em **"Salvar"**

---

## 🔗 Integração

### Relacionamentos
- **Atendimentos** estão vinculados a Pacientes e Médicos
- **Prontuários** estão vinculados a Pacientes e podem referenciar Atendimentos
- Possibilita rastreamento completo do histórico clínico

### Fluxo de Trabalho Sugerido
1. Cadastrar Paciente
2. Cadastrar Médico
3. Agendar Consulta
4. Registrar Atendimento
5. Criar/Atualizar Prontuário
6. Acompanhar Evolução

---

## ✨ Recursos Especiais

### Cálculo Automático de IMC
O sistema calcula automaticamente o IMC e classifica em:
- Abaixo do peso (< 18.5)
- Peso normal (18.5 - 24.9)
- Sobrepeso (25 - 29.9)
- Obesidade Grau I (30 - 34.9)
- Obesidade Grau II (35 - 39.9)
- Obesidade Grau III (≥ 40)

### Validações
- Campos obrigatórios são validados
- Valores numéricos são verificados
- Relacionamentos são garantidos por chaves estrangeiras

### Usabilidade
- Interface intuitiva com abas
- Botões coloridos por função
- Tabelas com seleção fácil
- Campos de texto amplos para informações detalhadas

---

## 📊 Estatísticas

### Linhas de Código Adicionadas
- **Models**: ~400 linhas
- **DAOs**: ~600 linhas
- **Views**: ~1200 linhas
- **Total**: ~2200 linhas de código

### Funcionalidades Implementadas
- ✅ 2 novos módulos completos
- ✅ 2 novas tabelas no banco
- ✅ 6 novos arquivos Java
- ✅ CRUD completo para ambas entidades
- ✅ Interfaces gráficas profissionais
- ✅ Cálculos automáticos (IMC)
- ✅ Validações e tratamento de erros

---

## 🔧 Manutenção

### Para Adicionar Novos Campos
1. Atualizar a classe Model
2. Atualizar o DAO (inserir, atualizar, extrair)
3. Atualizar o DatabaseInitializer
4. Adicionar campos na View
5. Atualizar métodos de formulário

### Para Adicionar Novas Funcionalidades
- Seguir o padrão MVC existente
- Usar as classes DAO para persistência
- Manter consistência visual
- Documentar alterações

---

## 📝 Notas Importantes

1. **Backup**: Sempre faça backup do banco de dados antes de modificações
2. **Testes**: Teste todas as operações CRUD após alterações
3. **Validações**: Adicione validações conforme necessário
4. **Segurança**: Em produção, implemente controle de acesso
5. **Performance**: Para grandes volumes, considere índices no banco

---

## 🎯 Próximos Passos Sugeridos

- [ ] Adicionar relatórios de atendimentos
- [ ] Implementar busca avançada
- [ ] Adicionar gráficos de evolução do paciente
- [ ] Exportar prontuários em PDF
- [ ] Integração com sistemas de convênio
- [ ] Agenda integrada com atendimentos
- [ ] Notificações de retorno
- [ ] Histórico de alterações

---

**Versão:** 2.0  
**Data:** Novembro 2025  
**Desenvolvido para:** Clinicax - Sistema de Gerenciamento Médico
