<template>
  <div class="card cep-card">
    <div class="card-content">
      <div class="content">
        <h2 class="title is-4">Encontre um endereço por CEP</h2>
        <p class="has-text-grey">Digite um CEP válido com 8 números e pressione Enter ou clique em buscar.</p>
      </div>

      <b-field label="CEP" :type="cepDigitado && !cepValido ? 'is-danger' : null" :message="cepDigitado && !cepValido ? 'Digite 8 números (ex: 01001-000)' : null">
        <b-input
          v-model="cepDigitado"
          maxlength="9"
          placeholder="00000-000"
          icon="map-marker-radius"
          @input="aplicarMascaraCep"
          @keyup.native.enter="encontrarEndereco"
        />
      </b-field>

      <div class="buttons">
        <b-button
          type="is-primary"
          icon-left="magnify"
          :loading="isEspera"
          :disabled="!cepValido || isEspera"
          @click="encontrarEndereco"
        >
          Buscar CEP
        </b-button>
        <b-button
          type="is-light"
          icon-left="delete-sweep"
          :disabled="dados.length === 0 || isEspera"
          @click="limparHistorico"
        >
          Limpar histórico
        </b-button>
      </div>

      <div class="is-flex is-justify-content-space-between is-align-items-center mb-3">
        <h3 class="title is-5 mb-0">Consultas realizadas</h3>
        <b-dropdown position="is-bottom-left" :disabled="colunas.length <= 1">
          <template #trigger>
            <b-button icon-left="filter-variant" size="is-small">Colunas</b-button>
          </template>
          <b-dropdown-item
            v-for="(coluna, index) in colunas"
            :key="index"
            custom
            paddingless
            class="px-4 py-2"
          >
            <b-checkbox v-model="coluna.visible">{{ coluna.label }}</b-checkbox>
          </b-dropdown-item>
        </b-dropdown>
      </div>

      <b-table
        :data="dados"
        :columns="colunasVisiveis"
        striped
        hoverable
        narrowed
        mobile-cards
        :paginated="dados.length > 5"
        :per-page="5"
      >
        <template #empty>
          <div class="has-text-centered py-5">
            Nenhuma consulta ainda. Faça sua primeira busca acima.
          </div>
        </template>
      </b-table>
    </div>

    <b-loading :is-full-page="true" :active.sync="isEspera" />
  </div>
</template>

<script>
import axios from 'axios'

const STORAGE_KEY = 'dados'

export default {
  data() {
    return {
      cepDigitado: '',
      dados: [],
      colunas: [
        { field: 'cep', label: 'CEP', visible: true },
        { field: 'logradouro', label: 'Logradouro', visible: true },
        { field: 'complemento', label: 'Complemento', visible: false },
        { field: 'bairro', label: 'Bairro', visible: true },
        { field: 'localidade', label: 'Cidade', visible: true },
        { field: 'uf', label: 'UF', visible: true },
        { field: 'ibge', label: 'IBGE', visible: false },
        { field: 'ddd', label: 'DDD', visible: false },
      ],
      isEspera: false,
    }
  },
  computed: {
    cepNumerico() {
      return this.cepDigitado.replace(/\D/g, '')
    },
    cepValido() {
      return this.cepNumerico.length === 8
    },
    colunasVisiveis() {
      return this.colunas.filter((coluna) => coluna.visible)
    },
  },
  mounted() {
    const dadosSalvos = localStorage.getItem(STORAGE_KEY)
    if (!dadosSalvos) return

    try {
      this.dados = JSON.parse(dadosSalvos)
    } catch (error) {
      this.dados = []
      localStorage.removeItem(STORAGE_KEY)
    }
  },
  methods: {
    aplicarMascaraCep() {
      const somenteNumeros = this.cepNumerico.slice(0, 8)
      this.cepDigitado = somenteNumeros.replace(/^(\d{5})(\d{0,3})$/, (_, parte1, parte2) =>
        parte2 ? `${parte1}-${parte2}` : parte1,
      )
    },
    salvarDados() {
      localStorage.setItem(STORAGE_KEY, JSON.stringify(this.dados))
    },
    limparHistorico() {
      this.dados = []
      localStorage.removeItem(STORAGE_KEY)
      this.$buefy.toast.open({
        message: 'Histórico de consultas limpo.',
        type: 'is-info',
      })
    },
    async encontrarEndereco() {
      if (!this.cepValido) {
        this.$buefy.notification.open({
          message: 'Digite um CEP válido com 8 números.',
          type: 'is-warning',
        })
        return
      }

      this.isEspera = true
      try {
        const { data } = await axios.get(`https://viacep.com.br/ws/${this.cepNumerico}/json/`)

        if (data.erro) {
          this.$buefy.notification.open({
            message: 'CEP não encontrado.',
            type: 'is-danger',
          })
          return
        }

        const indiceExistente = this.dados.findIndex((item) => item.cep === data.cep)
        if (indiceExistente >= 0) {
          this.dados.splice(indiceExistente, 1)
        }

        this.dados.unshift({ ...data })
        this.salvarDados()
        this.cepDigitado = ''

        this.$buefy.toast.open({
          message: `CEP ${data.cep} encontrado com sucesso!`,
          type: 'is-success',
        })
      } catch (error) {
        this.$buefy.notification.open({
          message: 'Erro ao buscar CEP. Tente novamente em instantes.',
          type: 'is-danger',
        })
      } finally {
        this.isEspera = false
      }
    },
  },
}
</script>

<style scoped>
.cep-card {
  border-radius: 14px;
}

.mb-0 {
  margin-bottom: 0;
}

.mb-3 {
  margin-bottom: 1rem;
}

.py-5 {
  padding-top: 1.5rem;
  padding-bottom: 1.5rem;
}

.buttons {
  margin-top: 0.5rem;
  margin-bottom: 1.25rem;
}
</style>
