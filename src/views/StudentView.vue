<script setup>
import { ref } from 'vue'

const adicionar = ref(false);

const aluno = ref({
  nome: null,
  sobrenome: null,
  email: null,
  idade: null,
  turma: null,
  curso: null,
})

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

function adicionarAluno() {
  items.value.push(aluno.value)

  aluno.value = {
  nome: null,
  sobrenome: null,
  email: null,
  idade: null,
  turma: null,
  curso: null,
};

alert("Aluno Adicionado com Sucesso!!");

adicionar.value = false;

}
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
            <v-dialog v-model="adicionar" width="800px">
              <v-card title="Adicionar aluno">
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
                          ></v-text-field>
                        </v-col>

                        <v-col cols="12" md="6">
                          <v-text-field
                            v-model="aluno.sobrenome"
                            :counter="20"
                            label="Sobrenome"
                            required
                          ></v-text-field>
                        </v-col>

                        <v-col cols="12" md="6">
                          <v-text-field
                            v-model="aluno.email"
                            label="E-mail"
                            required
                          ></v-text-field>
                        </v-col>
                        <v-col cols="12" md="6">
                          <v-text-field
                            v-model="aluno.idade"
                            type="Number"
                            label="Idade"
                            required
                          ></v-text-field>
                        </v-col>
                        <v-col cols="12" md="6">
                          <v-text-field
                            v-model="aluno.turma"
                            :counter="20"
                            label="Turma"
                            required
                          ></v-text-field>
                        </v-col>
                        <v-col cols="12" md="6">
                          <v-text-field
                            v-model="aluno.curso"
                            :counter="20"
                            label="Curso"
                            required
                          ></v-text-field>
                        </v-col>
                      </v-row>
                    </v-container>
                  </v-card-text>
                  <v-card-actions class="d-flex flex-wrap justify-end ga-2 pt-4">
                    <v-btn type="button" variant="text" @click="adicionar = false">
                      Cancelar
                    </v-btn>
                    <v-btn type="submit" color="primary" variant="flat"> Enviar </v-btn>
                  </v-card-actions>
                </v-form>
              </v-card>
            </v-dialog>
          </v-col>
          <v-col cols="12">
            <div class="d-flex flex-wrap align-center ga-2">
              <v-btn variant="outlined">Pesquisar</v-btn>
              <v-btn variant="text">Limpar</v-btn>
              <v-btn color="primary" class="ms-sm-auto" @click="adicionar = true">
                Adicionar aluno
              </v-btn>
            </div>
          </v-col>

          <v-col cols="12">
            <v-card variant="outlined" class="rounded-lg">
              <v-card-title class="px-4 py-3"> Alunos cadastrados </v-card-title>
              <v-data-table :headers="cabecalho" :items="items" item-value="id" hide-default-footer>
                <template #item.acoes="{ item }">
                  <div class="d-flex ga-1">
                    <v-tooltip text="Editar aluno" location="top">
                      <template #activator="{ props }">
                        <v-btn
                          v-bind="props"
                          icon="mdi-pencil"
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
                          icon="mdi-delete"
                          size="small"
                          variant="text"
                          color="error"
                          aria-label="Excluir aluno"
                          @click.stop="excluirAluno(item)"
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
