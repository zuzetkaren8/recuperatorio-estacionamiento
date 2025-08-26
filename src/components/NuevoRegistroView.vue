<template>
    <h1>{{ title }}</h1>

    <div class="container mt-4">
        <h2 class="mb-4">Nuevo Registro de Estacionamiento</h2>

        <form @submit.prevent="submit" novalidate>
            <div class="mb-3">
                <label class="form-label">Nombre del Empleado</label>
                <input v-model="registro.nombre"type="text" class="form-control" :class="{'is-invalid': v$.registro.nombre.$error}"/>
                <div class="invalid-feedback">
                    Nombre es obligatorio
                </div>
            </div>
            <div class="mb-3">
                <label class="form-label">Área de Trabajo</label>
                <select v-model="registro.area" class="form-control" :class="{'is-invalid': v$.registro.area.$error}">
                    <option disabled value="">Seleccione un área</option>
                    <option value="Producción">Producción</option>
                    <option value="Finanzas">Finanzas</option>
                    <option value="Contabilidad">Contabilidad</option>
                </select>
                <div class="invalid-feedback">
                    Área es obligatoria
                </div>
            </div>
            <div class="mb-3">
                <label class="form-label">Tipo de Vehículo</label>
                <select v-model="registro.tipoVehiculo" class="form-control" :class="{'is-invalid': v$.registro.tipoVehiculo.$error}">
                    <option disabled value="">Seleccione un tipo de vehículo</option>
                    <option value="automovil">Automovil</option>
                    <option value="moto">Motocicleta</option>
                </select>
                <div class="invalid-feedback">
                    Tipo de vehículo es obligatorio
                </div>
            </div>
            <div class="mb-3">
                <label class="form-label">Número de Placa</label>
                <input v-model="registro.placa" type="text" class="form-control" :class="{'is-invalid': v$.registro.placa.$error}"/>
                <div class="invalid-feedback">
                    Número de placa es obligatorio
                </div>
            </div>
            <div class="mb-3">
                <label class="form-label">Color del Vehículo</label>
                <input v-model="registro.color" type="text" class="form-control" :class="{'is-invalid': v$.registro.color.$error}"/>
                <div class="invalid-feedback">
                    Color del vehículo es obligatorio
                </div>
            </div>
            <button type="submit" class="btn btn-primary">Guardar</button>
        </form>
    </div>
</template>
<script>
import { reactive } from 'vue';
import useVuelidate from '@vuelidate/core';
import { required } from '@vuelidate/validators';

export default {
    name: 'NuevoRegistroView',
    data() {
        return {
            title: 'Estacionamiento',
            registro: reactive({
                nombre: '',
                area: '',
                tipoVehiculo: '',
                placa: '',
                color: ''
            }),
            v$: null
        }
    },
    components: {
        // Aquí puedes registrar componentes hijos si los hay
    },
    created() {
        const rules = {
            registro: {
                nombre: { required },
                area: { required },
                tipoVehiculo: { required },
                placa: { required },
                color: { required }
            }
        };
        this.v$ = useVuelidate(rules, { registro: this.registro });
    },
    methods: {
        async submit() {
            const isValid = await this.v$.$validate();
            if (!isValid) {
                alert('Por favor, complete todos los campos requeridos.');
                return
            }
            // Emitir el evento 'created' con los datos del nuevo registro
            this.$emit('created', { ...this.registro });

            // Reiniciar el formulario después de emitir el evento
            this.registro = reactive({
                nombre: '',
                area: '',
                tipoVehiculo: '',
                placa: '',
                color: ''
            });

            this.v$.$reset(); // Reiniciar la validación
        }
    }
};
</script>