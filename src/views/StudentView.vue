<script setup>
import { computed, ref } from 'vue'

const adicionar = ref(false);
const dialogFormulario = ref(false);
const dialogExclusao = ref(false);
const idEditando = ref(null);
const alunoParaExcluir = ref(null)

function confirmarExclusao(item) {
  alunoParaExcluir.value = item
  dialogExclusao.value = true
}

function excluirAluno() {
  items.value = items.value.filter((a) => a.id !== alunoParaExcluir.value.id)
  dialogExclusao.value = false
  alunoParaExcluir.value = null
  notificar('Aluno excluído.')
}

const modoEdicao = computed(() => idEditando.value !== null);

function abrirAdicionar() {
  idEditando.value = null
  aluno.value = alunoVazio()
  dialogFormulario.value = true
}

let proximoId = 1;

function adicionarAluno() {
  if (modoEdicao.value) {
   const indice = items.value.findIndex((a) => a.id === idEditando.value)

   if (indice > -1) {
    items.value[indice] = {...aluno.value, id: idEditando.value}
   }
  } else {
    items.value.push({...aluno.value, id: proximoId++})
    notificar('Aluno adicionado com sucesso!')
  }
   fecharFormulario()
}

function editarAluno(item) {
  idEditando.value = item.id;
  aluno.value = { ...item };
  dialogFormulario.value = true;
}

function fecharFormulario() {
  dialogFormulario.value = false
  idEditando.value = null
  aluno.value = alunoVazio()
}

const snackbar = ref({ mostrar: false, texto: '' })

function notificar(texto) {
  snackbar.value = {mostrar: true, texto: texto}
}

const alunoVazio = () => ({
  nome: null,
  sobrenome: null,
  email: null,
  idade: null,
  turma: null,
  curso: null,
})

const aluno = ref(alunoVazio());

const cabecalho = ref([
  { title: 'Nome', key: 'nome' },
  { title: 'Sobrenome', key: 'sobrenome' },
  { title: 'E-mail', key: 'email' },
  { title: 'Idade', key: 'idade' },
  { title: 'Turma', key: 'turma' },
  { title: 'Curso', key: 'curso' },
  { title: 'Ações', key: 'acoes' },
]);

const items = ref([]);
</script>

<template>
  <v-app>
    <!-- Navegação pronta. Construa seu projeto na área de conteúdo abaixo. -->
    <v-app-bar color="surface" flat border="b">
      <v-container class="d-flex align-center ga-3 py-0">
        <h1 class="student-title">Área livre</h1>
        <v-spacer />
        <v-btn href="#original" variant="outlined" rounded="lg" size="small">
          ← Voltar ao Welcome
        </v-btn>
      </v-container>
    </v-app-bar>

    <v-main class="student-main" aria-label="Área de criação do aluno">
      <v-container class="py-8">
        <v-row>
          <v-col cols="12">
            <v-dialog v-model="dialogFormulario" width="800px" persistent>
              <v-card
                :title="modoEdicao ? 'Editar Aluno' : 'Adicionar aluno'"
                :prepend-icon="modoEdicao ? 'mdi-account-edit' : 'mdi-account-plus'"
              >
                <v-form @submit.prevent="adicionarAluno">
                  <v-card-text>
                    <v-container>
                      <v-row>
                        <v-col cols="12" md="6">
                          <v-text-field
                            v-model="aluno.nome"
                            :counter="20"
                            label="Nome"
                            required
                            :rules="[obrigatorio]"
                            prepend-inner-icon="mdi-account"
                          ></v-text-field>
                        </v-col>

                        <v-col cols="12" md="6">
                          <v-text-field
                            v-model="aluno.sobrenome"
                            :counter="20"
                            label="Sobrenome"
                            required
                            :rules="[obrigatorio]"
                            prepend-inner-icon="mdi-account-outline"
                          ></v-text-field>
                        </v-col>

                        <v-col cols="12" md="6">
                          <v-text-field
                            v-model="aluno.email"
                            label="E-mail"
                            required
                            :rules="[obrigatorio]"
                            prepend-inner-icon="mdi-email-outline"
                          ></v-text-field>
                        </v-col>
                        <v-col cols="12" md="6">
                          <v-text-field
                            v-model="aluno.idade"
                            type="Number"
                            label="Idade"
                            required
                            :rules="[obrigatorio]"
                            prepend-inner-icon="mdi-cake-varient-outline"
                          ></v-text-field>
                        </v-col>
                        <v-col cols="12" md="6">
                          <v-text-field
                            v-model="aluno.turma"
                            :counter="20"
                            label="Turma"
                            required
                            :rules="[obrigatorio]"
                            prepend-inner-icon="mdi-google-classroom"
                          ></v-text-field>
                        </v-col>
                        <v-col cols="12" md="6">
                          <v-text-field
                            v-model="aluno.curso"
                            :counter="20"
                            label="Curso"
                            required
                            :rules="[obrigatorio]"
                            prepend-inner-icon="mdi-school-outline"
                          ></v-text-field>
                        </v-col>
                      </v-row>
                    </v-container>
                  </v-card-text>
                  <v-card-actions class="d-flex flex-wrap justify-end ga-2 pt-4">
                    <v-btn type="button" variant="text" @click="fecharFormulario"> Cancelar </v-btn>

                    <v-btn
                      type="submit"
                      color="primary"
                      variant="flat"
                      prepend-icon="mdi-content-save-outline"
                    >
                      {{ modoEdicao ? 'Salvar': 'Enviar'}}
                    </v-btn>
                  </v-card-actions>
                </v-form>
              </v-card>
            </v-dialog>

            <v-dialog v-model="dialogExclusao" max-width="440px">
              <v-card prepend-icon="mdi-alert-circle-outline" title="Excluir aluno">
                <v-card-text>
                  Tem certeza que deseja exluir
                  <strong>
                    {{ alunoParaExcluir?.nome + ' ' + alunoParaExcluir?.sobrenome }}
                  </strong>
                  ? Esta ação não pode ser desfeita.
                </v-card-text>
                <v-card-actions class="justify-end ga-2">
                  <v-btn variant="text" @click="dialogExclusao = false">Cancelar</v-btn>
                  <v-btn
                    color="error"
                    variant="flat"
                    prepend-icon="mdi-delete"
                    @click="excluirAluno"
                    >Excluir</v-btn
                  >
                </v-card-actions>
              </v-card>
            </v-dialog>
          </v-col>
          <v-col cols="12">
            <div class="d-flex flex-wrap align-center ga-2">
              <v-btn variant="outlined">Pesquisar</v-btn>
              <v-btn variant="text">Limpar</v-btn>
              <v-btn color="primary" class="ms-sm-auto" @click="abrirAdicionar">
                Adicionar aluno
              </v-btn>
            </div>
          </v-col>

          <v-col cols="12">
            <v-card variant="outlined" class="rounded-lg">
              <v-card-title class="px-4 py-3"> Alunos cadastrados </v-card-title>
              <v-data-table
                :headers="cabecalho"
                :items="items"
                item-value="id"
                hide-default-footer
                no-data-text="Nenhum aluno cadastrado"
              >
                <template #item.acoes="{ item }">
                  <div class="d-flex justify-end ga-1">
                    <v-tooltip text="Editar aluno" location="top">
                      <template #activator="{ props }">
                        <v-btn
                          v-bind="props"
                          icon="mdi-pencil-outline"
                          size="small"
                          variant="text"
                          color="primary"
                          aria-label="Editar aluno"
                          @click.stop="editarAluno(item)"
                        />
                      </template>
                    </v-tooltip>

                    <v-tooltip text="Excluir aluno" location="top">
                      <template #activator="{ props }">
                        <v-btn
                          v-bind="props"
                          icon="mdi-delete-outline"
                          size="small"
                          variant="text"
                          color="error"
                          aria-label="Excluir aluno"
                          @click.stop="confirmarExclusao(item)"
                        />
                      </template>
                    </v-tooltip>
                  </div>
                </template>
              </v-data-table>
            </v-card>
          </v-col>
        </v-row>
      </v-container>
      <v-snackbar v-model="snackbar.mostrar" color="success" timeout="2500">
        {{ snackbar.texto }}
      </v-snackbar>
    </v-main>
  </v-app>
</template>

<style scoped>
/* Estilos da sua criação: adicione classes aqui. */
.student-title {
  font-size: 1rem;
  font-weight: 700;
}

.student-main {
  background: #fff;
}
</style>
