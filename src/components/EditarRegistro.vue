<template>
    <div class="container mt-4">
        <h4>Editar Registro de Estacionamiento</h4>
        <form @submit.prevent="emitirDatosEditados" novalidate>
            <div class="mb-3">
                <label class="form-label">Nombre del Empleado</label>
                <input v-model="editado.nombre" type="text" class="form-control" required />
            </div>
            <div class="mb-3">
                <label class="form-label">Área de Trabajo</label>
                <select v-model="editado.area" class="form-control" required>
                    <option disabled value="">Seleccione un área</option>
                    <option value="Producción">Producción</option>
                    <option value="Finanzas">Finanzas</option>
                    <option value="Contabilidad">Contabilidad</option>
                </select>
            </div>
            <div class="mb-3">
                <label class="form-label">Tipo de Vehículo</label>
                <select v-model="editado.tipoVehiculo" class="form-control" required>
                    <option disabled value="">Seleccione un tipo de vehículo</option>
                    <option value="Automovil">Automovil</option>
                    <option value="Moto">Motocicleta</option>
                </select>
            </div>
            <div class="mb-3">
                <label class="form-label">Número de Placa</label>
                <input v-model="editado.placa" type="text" class="form-control" required />
            </div>
            <div class="mb-3">
                <label class="form-label">Color del Vehículo</label>
                <input v-model="editado.color" type="text" class="form-control" required />
            </div>
            <button type="submit" class="btn btn-primary">Guardar Cambios</button>
        </form>
    </div>
</template>

<script>
export default {
    name: 'EditarRegistro',
    props: {
        registro: {
            type: Object,
            required: true
        }
    },
    data() {
        return {
            editado: { ...this.registro }
        };
    },
    methods: {
        emitirDatosEditados() {
            this.$emit('update', this.editado);
        }
    }
};
</script>