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
]);

const items = ref([]);

function adicionarAluno() {
alert("Adicionar aluno");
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
                <v-card-text>
                  <v-form @submit.prevent="adicionarAluno">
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
                    <v-btn class="ms-auto" text="Cancelar" @click="adicionar = false"></v-btn>
                    <v-btn type="submit" text="Enviar"></v-btn>
                  </v-form>
                </v-card-text>
                <template v-slot:actions> </template>
              </v-card>
            </v-dialog>
          </v-col>
          <v-col cols="auto"><v-btn>Pesquisar</v-btn> </v-col>
          <v-col cols="auto"><v-btn>Limpar</v-btn> </v-col>
          <v-col cols="auto"><v-btn @click="adicionar = true">Adicionar</v-btn> </v-col>
          <v-col cols="12">
            <v-data-table
              :headers="cabecalho"
              :items="items"
              item-value="id"
              hide-default-footer
            ></v-data-table>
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
