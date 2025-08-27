<template>
    <div class="container">
        <h1>{{ title }}</h1>
        <p><button type="button" class="btn btn-primary" @click="nuevoRegistro()">Nuevo Registro</button></p>
        <div class="mb-3">
            <div class="registros">
                <span class="registros-text" id="filbus-registros">Filtrar por Tipo de Vehiculo</span>
                <select v-model="tipoSeleccionado" id="tipo" class="form-select">
                    <option disabled value="">Seleccione un tipo</option>
                    <option value="">Todos</option>
                    <option v-for="tipo in tiposVehiculos" :key="tipo" :value="tipo">
                        {{ tipo }}
                    </option>
                </select>
            </div>
        </div>
        <div class="mb-3">
            <div class="registros">
                <span class="registros-text" id="filbus-registros">Buscar por nombre</span>
                <input type="search" v-model="nombreBuscado" class="form-control"></input>
            </div>
        </div>
        <div>
            <table class="table table-bordered border-primary">
                <thead>
                    <tr>
                        <th scope="col">id</th>
                        <th scope="col">Nombre Empleado</th>
                        <th scope="col">Area en la que Trabaja</th>
                        <th scope="col">Tipo de Vehiculo</th>
                        <th scope="col">Numero de Placa</th>
                        <th scope="col">Color del Vehiculo</th>
                        <th></th>
                    </tr>
                </thead>
                <tbody>
                    <tr v-for="(registro, index) in getRegistros" :key="registro.id">
                        <th scope="row">{{ registro.id }}</th>
                        <td>{{ registro.nombre }}</td>
                        <td>{{ registro.area }}</td>
                        <td>{{ registro.tipoVehiculo }}</td>
                        <td>{{ registro.placa }}</td>
                        <td>{{ registro.color }}</td>
                        <td>
                            <button type="button" class="btn btn-primary" @click="abrirRegistro(index)">
                                Editar
                            </button>
                        </td>
                    </tr>
                </tbody>
            </table>
        </div>
    </div>

    <div class="modal fade" id="modalEditarRegistro" tabindex="-1" aria-labelledby="modalEditarRegistroLabel" aria-hidden="true"
        ref="modalRef">
        <div class="modal-dialog">
            <div class="modal-content">
                <div class="modal-header">
                    <h5 class="modal-title" id="modalEditarRegistroLabel">Editar Registro</h5>
                    <button type="button" class="btn-close" data-bs-dismiss="modal" aria-label="Cerrar"></button>
                </div>
                <div class="modal-body">
                    <!-- Contenido del modal para editar registro -->
                    <EditarRegistro v-if="modalRegistro == 'editar' && registroSeleccionado" :registro="registroSeleccionado" @update="guardarEdicion"
                        @cancelar="cerrarRegistro" />
                    <NuevoRegistroView v-if="modalRegistro == 'crear'" @created="agregarNuevoRegistro($event)"></NuevoRegistroView>
                </div>
            </div>
        </div>
    </div>
</template>

<script>
import EditarRegistro from "../components/EditarRegistro.vue";
import NuevoRegistroView from "../components/NuevoRegistroView.vue";
import axios from "axios";

export default {
    name: "RegistroView",
    data() {
        return {
            title: "Registros de Estacionamiento",
            registros: [],
            modalBootstrapInstance: null,
            registroSeleccionado: null,
            indiceSeleccionado: 0,
            tiposVehiculos: [
                'Automovil',
                'Moto',
            ],
            tipoSeleccionado: "",
            nombreBuscado: "",
            modalRegistro: "crear"
        };
    },
    components: {
        EditarRegistro,
        NuevoRegistroView
    },
    mounted() {
        this.$nextTick(() => {
            if (this.$refs.modalRef) {
                this.modalBootstrapInstance = new bootstrap.Modal(this.$refs.modalRef);
            } else {
                console.error("No se encontró la referencia al modal.");
            }
        });
        
        axios.get('http://localhost:3000/registros')
            .then(response => {
                this.registros = response.data;
            })
            .catch(error => {
                console.error("Error al obtener los registros:", error);
            });
    },
    methods: {
        nuevoRegistro() {
            this.modalRegistro = "crear";
            if (this.modalBootstrapInstance) {
                this.modalBootstrapInstance.show();
            } else {
                console.error("La instancia de Bootstrap Modal no está inicializada.");
            }
        },
        abrirRegistro(index) {
            this.registroSeleccionado = null;
            this.indiceSeleccionado = index;
            this.modalRegistro = "editar";
            setTimeout(() => {
                if (this.modalBootstrapInstance) {
                    this.modalBootstrapInstance.show();
                    this.registroSeleccionado = { ...this.registros[index] };
                } else {
                    console.error("La instancia de Bootstrap Modal no está inicializada.");
                }
            }, 0);
        },
        cerrarRegistro() {
            if (this.modalBootstrapInstance) {
                this.modalBootstrapInstance.hide();
            }
        },
        guardarEdicion(registroEditado) {
            console.log("Registro editado:", registroEditado);
            axios.put(`http://localhost:3000/registros/${registroEditado.id}`, registroEditado)
                .then(response => {
                    this.registros[this.indiceSeleccionado] = response.data;
                    this.cerrarRegistro();
                })
                .catch(error => {
                    console.error("Error al guardar la edición del registro:", error);
                });
        },
        agregarNuevoRegistro($event) {
            const maxId = this.registros.length ? Math.max(...this.registros.map(registro => registro.id)) : 0;
            $event['id'] = maxId + 1;
            
            axios.post('http://localhost:3000/registros', $event)
                .then(response => {
                    this.registros.push(response.data);
                    this.cerrarRegistro();
                })
                .catch(error => {
                    console.error("Error al agregar el nuevo registro:", error);
                });
        }
    },
    computed: {
        getRegistros() {
            let result = [...this.registros];
            if (this.tipoSeleccionado !== "") {
                result = this.registros.filter((registro) => { 
                    return registro.tipoVehiculo === this.tipoSeleccionado; 
                });
            }

            if(this.nombreBuscado !== "") {
                result = result.filter((registro) => { 
                    const _nombre = registro.nombre || "";
                    const _textToSearch = this.nombreBuscado || "";
                    return _nombre.toLowerCase().includes(_textToSearch.toLocaleLowerCase()); 
                });
            }

            return result;
        }
    }
}
</script>