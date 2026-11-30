<template>
    <Box>
        <div class="columns">
            <div class="column is-7">
                {{ tarefa.descricao || 'Tarefa sem descrição' }}
            </div>
            <div class="column">
                <Cronometro :tempoEmSegundos="tarefa.duracaoEmSegundos"/>
            </div>
        </div>
    </Box>
</template>

<script lang="ts">
import Cronometro from './Cronometro.vue';
import { defineComponent, Prop, PropType } from 'vue';
import ITarefa from '@/interfaces/ITarefa.js';
import Box from './Box.vue';
export default defineComponent({
    name: "TarefaCards",
    components: {
        Cronometro,
        Box
    },
    props: {
        tarefa: {
            type: Object as PropType<ITarefa>,
            required: true
        }
    }
})

</script>


