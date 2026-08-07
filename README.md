# PROJETO-typescript-1.0
// ==========================================
// 1. TIPOS E INTERFACES DA APLICAÇÃO
// ==========================================

type Priority = 'low' | 'medium' | 'high';
type Status = 'pending' | 'in_progress' | 'completed';

interface Task {
  id: string;
  title: string;
  description?: string;
  priority: Priority;
  status: Status;
  createdAt: Date;
  updatedAt: Date;
}

interface ProjectStats {
  total: number;
  completed: number;
  pending: number;
  completionRate: string;
}

// ==========================================
// 2. HELPER DE CORES E FORMATAÇÃO (ANSI)
// ==========================================

const Color = {
  reset: '\x1b[0m',
  bold: '\x1b[1m',
  dim: '\x1b[2m',
  
  // Cores de texto
  red: '\x1b[31m',
  green: '\x1b[32m',
  yellow: '\x1b[33m',
  blue: '\x1b[34m',
  cyan: '\x1b[36m',
  gray: '\x1b[90m',
};

// ==========================================
// 3. CLASSE PRINCIPAL (TASK MANAGER)
// ==========================================

class TaskManager {
  private tasks: Map<string, Task> = new Map();

  /**
   * Cria e armazena uma nova tarefa
   */
  public createTask(title: string, priority: Priority = 'medium', description?: string): Task {
    const newTask: Task = {
      id: crypto.randomUUID().substring(0, 8), // ID simplificado para exibição
      title,
      description,
      priority,
      status: 'pending',
      createdAt: new Date(),
      updatedAt: new Date(),
    };

    this.tasks.set(newTask.id, newTask);
    return newTask;
  }

  /**
   * Atualiza o status de uma tarefa existente
   */
  public updateStatus(id: string, status: Status): Task | null {
    const task = this.tasks.get(id);
    if (!task) return null;

    task.status = status;
    task.updatedAt = new Date();
    this.tasks.set(id, task);
    return task;
  }

  /**
   * Calcula métricas e estatísticas gerais
   */
  public getStats(): ProjectStats {
    const allTasks = Array.from(this.tasks.values());
    const total = allTasks.length;
    const completed = allTasks.filter((t) => t.status === 'completed').length;
    const pending = total - completed;
    const rate = total > 0 ? ((completed / total) * 100).toFixed(1) : '0';

    return {
      total,
      completed,
      pending,
      completionRate: `${rate}%`,
    };
  }

  /**
   * Retorna todas as tarefas
   */
  public listAll(): Task[] {
    return Array.from(this.tasks.values());
  }
}

// ==========================================
// 4. FUNÇÕES DE RENDERIZAÇÃO VISUAL
// ==========================================

/**
 * Retorna a tag de prioridade colorida
 */
function formatPriority(priority: Priority): string {
  switch (priority) {
    case 'high':
      return `${Color.red}${Color.bold}[ALTA]${Color.reset}`;
    case 'medium':
      return `${Color.yellow}[MÉDIA]${Color.reset}`;
    case 'low':
      return `${Color.blue}[BAIXA]${Color.reset}`;
  }
}

/**
 * Retorna a tag de status colorida
 */
function formatStatus(status: Status): string {
  switch (status) {
    case 'completed':
      return `${Color.green}✔ Concluída${Color.reset}`;
    case 'in_progress':
      return `${Color.cyan}⏳ Em Andamento${Color.reset}`;
    case 'pending':
      return `${Color.gray}💤 Pendente${Color.reset}`;
  }
}

/**
 * Exibe a lista de tarefas formatada no terminal
 */
function printTaskList(tasks: Task[]): void {
  console.log(`\n${Color.bold}${Color.cyan}=== LISTA DE TAREFAS ===${Color.reset}\n`);

  if (tasks.length === 0) {
    console.log(`${Color.dim}Nenhuma tarefa encontrada.${Color.reset}`);
    return;
  }

  tasks.forEach((task) => {
    const pTag = formatPriority(task.priority);
    const sTag = formatStatus(task.status);
    
    console.log(`${Color.gray}ID: #${task.id}${Color.reset} | ${pTag} ${Color.bold}${task.title}${Color.reset}`);
    if (task.description) {
      console.log(`   ${Color.dim}Descrição: ${task.description}${Color.reset}`);
    }
    console.log(`   Status: ${sTag}`);
    console.log(`${Color.gray}--------------------------------------------------${Color.reset}`);
  });
}

/**
 * Exibe o painel de estatísticas no terminal
 */
function printDashboard(stats: ProjectStats): void {
  console.log(`\n${Color.bold}${Color.yellow}=== DASHBOARD DO PROJETO ===${Color.reset}\n`);
  console.log(`  Total de Tarefas : ${Color.bold}${stats.total}${Color.reset}`);
  console.log(`  Concluídas       : ${Color.green}${stats.completed}${Color.reset}`);
  console.log(`  Pendentes        : ${Color.yellow}${stats.pending}${Color.reset}`);
  console.log(`  Taxa de Conclusão: ${Color.bold}${Color.green}${stats.completionRate}${Color.reset}`);
  console.log(`\n${Color.gray}==================================================${Color.reset}\n`);
}

// ==========================================
// 5. EXECUÇÃO DE DEMONSTRAÇÃO
// ==========================================

const manager = new TaskManager();

// Criando tarefas
const t1 = manager.createTask('Configurar ambiente TS', 'high', 'Instalar dependências e tsc no celular');
const t2 = manager.createTask('Criar documentação README', 'medium', 'Escrever instruções de uso do projeto');
const t3 = manager.createTask('Subir código no GitHub', 'high');
const t4 = manager.createTask('Testar build de produção', 'low');

// Atualizando alguns status
manager.updateStatus(t1.id, 'completed');
manager.updateStatus(t2.id, 'in_progress');

// Exibindo os resultados formatados
printTaskList(manager.listAll());
printDashboard(manager.getStats());
