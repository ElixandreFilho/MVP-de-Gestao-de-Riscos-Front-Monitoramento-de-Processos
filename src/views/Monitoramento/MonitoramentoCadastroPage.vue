<script setup lang="ts">
import { computed, ref } from "vue"
import { useRoute, useRouter } from "vue-router"
import { IconArrowLeft, IconDeviceFloppy, IconSend } from "@tabler/icons-vue"
import { Portuguese } from "flatpickr/dist/l10n/pt"
import DatePicker from "../../components/DatePicker.vue"
import { useMonitoramentoStore } from "../../stores/monitoramentoStore"

const route = useRoute(); const router = useRouter(); const store = useMonitoramentoStore()
const existing = computed(() => route.query.id ? store.getAccessibleProposal(String(route.query.id)) : undefined)
const nome = ref(existing.value?.nome || ""); const unidade = ref(existing.value?.unidade || store.atorAtual.unidadeSigla || (store.atorAtual.perfil === "SECGOV" ? "SECGOV" : "")); const subunidade = ref(existing.value?.subunidade || ""); const ciclo = ref(existing.value?.ciclo || new Date().getFullYear().toString()); const descricao = ref(existing.value?.descricao || ""); const observacoes = ref(existing.value?.observacoes || ""); const modal = ref(false); const action = ref<"RASCUNHO" | "ENVIAR" | null>(null); const errors = ref<string[]>([])
const atencaoEspecial = ref(existing.value?.atencaoEspecial ?? null)
const analista = ref(existing.value?.analista ?? null)
const revisor = ref(existing.value?.revisor ?? null)
const processoSei = ref(existing.value?.processoSei ?? "")
const statusMapeamento = ref(existing.value?.statusMapeamento ?? "")
const statusRiscosOrganizacionais = ref(existing.value?.statusRiscosOrganizacionais ?? "")
const statusRiscosIntegridade = ref(existing.value?.statusRiscosIntegridade ?? "")
const dataAtualizacao = ref<string | null>(existing.value?.dataAtualizacao?.replace(/^(\d{2})\/(\d{2})\/(\d{4})$/, "$3-$2-$1") ?? null)
const calendarioPortugues = { ...Portuguese, monthAriaLabel: "Mês", yearAriaLabel: "Ano" }
const opcoesAtencao = [
    { title: "sim", value: "Sim" },
    { title: "não", value: "Não" },
]
function nomesAtores(nomeAtual?: string) {
    const nomes = new Set(store.atores.map((ator) => ator.nome))
    if (nomeAtual) nomes.add(nomeAtual)
    return [...nomes]
}

const nomesAnalistas = computed(() => nomesAtores(existing.value?.analista))
const nomesRevisores = computed(() => nomesAtores(existing.value?.revisor))
const isSecGov = computed(() => store.atorAtual.perfil === "SECGOV")
const podeEditarCamposAnalise = computed(() => store.atorAtual.id === "secgov-analista")
const unidades = computed(() => [...new Set(store.propostas.map((item) => item.unidade))].map((sigla) => ({ title: sigla === "SECGOV" ? "SECGOV — Secretaria de Governança" : sigla, value: sigla })))
function ask(value: "RASCUNHO" | "ENVIAR") { errors.value = []; action.value = value; modal.value = true }
function confirm() {
    const atorSelecionado = store.atores.find((ator) => ator.nome === analista.value)
    const dados = {
        nome: nome.value,
        unidade: unidade.value,
        subunidade: subunidade.value,
        ciclo: ciclo.value,
        descricao: descricao.value,
        observacoes: observacoes.value,
        processoSei: processoSei.value || undefined,
        dataAtualizacao: dataAtualizacao.value?.replace(/^(\d{4})-(\d{2})-(\d{2})$/, "$3/$2/$1"),
        ...(podeEditarCamposAnalise.value ? {
            atencaoEspecial: atencaoEspecial.value ?? undefined,
            analista: analista.value ?? undefined,
            analistaId: atorSelecionado?.id ?? (analista.value === existing.value?.analista ? existing.value?.analistaId : undefined),
            revisor: revisor.value ?? undefined,
            statusMapeamento: statusMapeamento.value || undefined,
            statusRiscosOrganizacionais: statusRiscosOrganizacionais.value || undefined,
            statusRiscosIntegridade: statusRiscosIntegridade.value || undefined,
        } : {}),
    }
    const proposal = existing.value || store.createProposal(dados, isSecGov.value ? "SECGOV" : "UNIDADE")
    if (existing.value) store.saveProposal(proposal.id, dados)
    if (action.value === "ENVIAR") { const result = store.submitProposal(proposal.id); if (!result.ok) { errors.value = result.errors; return } }
    modal.value = false; router.push({ name: "MonitoramentoDetalhes", params: { id: proposal.id } })
}
</script>

<template>
    <VContainer fluid class="cadastro-page"><div class="cadastro-header"><div><div class="breadcrumb">Monitoramento / Cadastro</div><h1>{{ existing ? "Editar proposta" : "Cadastrar proposta" }}</h1><p>Preencha os dados mínimos para salvar ou enviar a proposta para análise.</p></div><VBtn variant="outlined" @click="router.back()"><IconArrowLeft size="18" /> Voltar</VBtn></div><VAlert v-if="errors.length" type="error" variant="tonal" class="validation-alert"><div v-for="error in errors" :key="error">{{ error }}</div></VAlert>
        <VCard class="form-card">
            <h2>Identificação da proposta</h2>
            <div class="form-grid">
                <VTextField v-model="nome" label="Nome da proposta / processo" />
                <VSelect v-if="isSecGov" v-model="unidade" label="Unidade" :items="unidades" item-title="title" item-value="value" clearable />
                <VTextField v-else :model-value="unidade" label="Unidade" readonly />
                <VTextField v-model="ciclo" label="Ciclo / ano de referência" />
                <VTextField v-model="subunidade" label="Subunidade" />
                <VTextField :model-value="store.atorAtual.nome" label="Responsável pelo cadastro" readonly />
                <VTextField :model-value="isSecGov ? 'SECGOV' : 'UNIDADE'" label="Sigla da unidade" readonly />
                <div :class="{ 'cursor-pointer': !isSecGov }">
                    <VSelect v-model="atencaoEspecial" label="Necessidade de atenção" :items="opcoesAtencao" :disabled="!podeEditarCamposAnalise" clearable />
                    <VTooltip v-if="!isSecGov" activator="parent" text="Preenchimento exclusivo para a SecGov" />
                </div>
                <div :class="{ 'cursor-pointer': !isSecGov }">
                    <VAutocomplete v-model="analista" label="Quem analisa" :items="nomesAnalistas" :disabled="!podeEditarCamposAnalise" clearable />
                    <VTooltip v-if="!isSecGov" activator="parent" text="Preenchimento exclusivo para a SecGov" />
                </div>
                <VTextField v-model="processoSei" label="Processo SEI" />
                <div :class="{ 'cursor-pointer': !isSecGov }">
                    <VAutocomplete v-model="revisor" label="Quem revisa" :items="nomesRevisores" :disabled="!podeEditarCamposAnalise" clearable />
                    <VTooltip v-if="!isSecGov" activator="parent" text="Preenchimento exclusivo para a SecGov" />
                </div>
                <div :class="{ 'cursor-pointer': !isSecGov }">
                    <VTextField v-model="statusMapeamento" label="Mapeamento e modelagem do processo - status" :disabled="!podeEditarCamposAnalise" />
                    <VTooltip v-if="!isSecGov" activator="parent" text="Preenchimento exclusivo para a SecGov" />
                </div>
                <div :class="{ 'cursor-pointer': !isSecGov }">
                    <VTextField v-model="statusRiscosOrganizacionais" label="Gerenciamento dos riscos organizacionais e/ou integridade - status" :disabled="!podeEditarCamposAnalise" />
                    <VTooltip v-if="!isSecGov" activator="parent" text="Preenchimento exclusivo para a SecGov" />
                </div>
                <div role="group" aria-labelledby="data-atualizacao-label">
                    <div id="data-atualizacao-label" class="text-body-2 mb-1">Data de atualização do processo da unidade</div>
                    <DatePicker v-model="dataAtualizacao" :locale="calendarioPortugues" placeholder="dd/mm/aaaa" />
                </div>
                <div :class="{ 'cursor-pointer': !isSecGov }">
                    <VTextField v-model="statusRiscosIntegridade" label="Gerenciamento dos riscos de integridade - status BI" :disabled="!podeEditarCamposAnalise" />
                    <VTooltip v-if="!isSecGov" activator="parent" text="Preenchimento exclusivo para a SecGov" />
                </div>
            </div>
            <VDivider class="section-divider" />
        </VCard><div class="form-actions"><VBtn variant="outlined" @click="ask('RASCUNHO')"><IconDeviceFloppy size="18" /> Salvar rascunho</VBtn><VBtn color="primary" @click="ask('ENVIAR')"><IconSend size="18" /> Enviar proposta</VBtn></div><VDialog v-model="modal" max-width="460"><VCard><VCardTitle>{{ action === 'ENVIAR' ? 'Enviar proposta?' : 'Salvar rascunho?' }}</VCardTitle><VCardText>{{ action === 'ENVIAR' ? 'A proposta será disponibilizada para análise da SecGov.' : 'A proposta será salva como rascunho.' }}</VCardText><VCardActions><VSpacer /><VBtn variant="text" @click="modal=false">Cancelar</VBtn><VBtn color="primary" @click="confirm">Confirmar</VBtn></VCardActions></VCard></VDialog></VContainer>
</template>

<style scoped>
.cadastro-page{min-height:100%;padding:24px;background:#f5f7fb;box-sizing:border-box}.cadastro-header{display:flex;justify-content:space-between;align-items:flex-start;gap:20px;margin-bottom:18px}.breadcrumb{font-size:12px;color:#64748b}.cadastro-header h1{margin:8px 0 4px;color:#172033;font-size:28px}.cadastro-header p{margin:0;color:#64748b}.validation-alert{max-width:1120px;margin-bottom:16px}.form-card{display:block;width:100%;max-width:1120px;box-sizing:border-box;padding:22px;border:1px solid #d8deea}.form-card h2{margin:0 0 16px;color:#172033;font-size:16px}.form-grid{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:16px}.section-divider{margin:8px 0 20px}.form-actions{display:flex;width:100%;max-width:1120px;justify-content:flex-end;gap:10px;margin-top:14px}.form-actions svg{margin-right:6px}@media(max-width:700px){.cadastro-header,.form-actions{flex-direction:column}.form-grid{grid-template-columns:1fr}.form-actions .v-btn{width:100%}}
</style>
