<template>
    <div class="min-h-screen bg-gray-50 py-8 px-4">
        <div class="max-w-3xl mx-auto">
            <!-- Header -->
            <div class="bg-white shadow-sm border-b border-gray-200 px-6 py-4 mb-6">
                <div class="flex items-center justify-between">
                    <div class="flex items-center space-x-3">
                        <div class="bg-blue-600 text-white px-3 py-1 rounded font-bold text-sm">
                            we
                        </div>
                        <span class="text-gray-600 text-sm">About us</span>
                    </div>
                    <h1 class="text-xl font-semibold text-gray-800">Help Center</h1>
                    <div class="flex items-center space-x-4 text-sm">
                        <button class="text-gray-600 hover:text-gray-800">Contact Support</button>
                        <button class="text-gray-400">🔍</button>
                        <span class="text-gray-600">When can we help you with?</span>
                    </div>
                </div>
            </div>

            <!-- Form -->
            <div class="bg-white rounded-lg shadow-sm p-8">
                <!-- Messaggio di successo -->
                <div v-if="submitSuccess"
                    class="mb-6 bg-green-50 border border-green-200 text-green-800 px-4 py-3 rounded">
                    ✓ La tua richiesta è stata inviata con successo!
                </div>

                <div class="space-y-6">
                    <!-- Email address -->
                    <div>
                        <label class="block text-sm font-medium text-gray-700 mb-2">
                            Your email address
                        </label>
                        <input v-model="form.email" type="email" required
                            class="w-full px-4 py-2 border border-gray-300 rounded focus:ring-2 focus:ring-blue-500 focus:border-transparent outline-none"
                            :class="{ 'border-red-500': errors.email }" />
                        <p v-if="errors.email" class="mt-1 text-sm text-red-600">{{ errors.email }}</p>
                    </div>

                    <!-- WeTransfer account email -->
                    <div>
                        <label class="block text-sm font-medium text-gray-700 mb-2">
                            WeTransfer account email
                        </label>
                        <input v-model="form.weTransferEmail" type="email" required
                            class="w-full px-4 py-2 border border-gray-300 rounded focus:ring-2 focus:ring-blue-500 focus:border-transparent outline-none"
                            :class="{ 'border-red-500': errors.weTransferEmail }" />
                        <p class="mt-1 text-xs text-gray-500">
                            Please provide the email address associated with your WeTransfer account. This will enable
                            us to speed up the process of locating your account.
                        </p>
                        <p v-if="errors.weTransferEmail" class="mt-1 text-sm text-red-600">{{ errors.weTransferEmail }}
                        </p>
                    </div>

                    <!-- Topic selection -->
                    <div>
                        <label class="block text-sm font-medium text-gray-700 mb-2">
                            Please select a topic
                        </label>
                        <select v-model="form.topic" required
                            class="w-full px-4 py-2 border border-gray-300 rounded focus:ring-2 focus:ring-blue-500 focus:border-transparent outline-none bg-white">
                            <option value="" disabled>-</option>
                            <option v-for="topic in topics" :key="topic" :value="topic">
                                {{ topic }}
                            </option>
                        </select>
                    </div>

                    <!-- Version selection -->
                    <div>
                        <label class="block text-sm font-medium text-gray-700 mb-2">
                            Which version of WeTransfer are you using?
                        </label>
                        <select v-model="form.version" required
                            class="w-full px-4 py-2 border border-gray-300 rounded focus:ring-2 focus:ring-blue-500 focus:border-transparent outline-none bg-white">
                            <option value="" disabled>-</option>
                            <option v-for="version in versions" :key="version" :value="version">
                                {{ version }}
                            </option>
                        </select>
                    </div>

                    <!-- Short description -->
                    <div>
                        <label class="block text-sm font-medium text-gray-700 mb-2">
                            Short description of your issue (max. 10 words)
                        </label>
                        <input v-model="form.shortDescription" type="text" required
                            class="w-full px-4 py-2 border border-gray-300 rounded focus:ring-2 focus:ring-blue-500 focus:border-transparent outline-none"
                            :class="{ 'border-red-500': errors.shortDescription }" />
                        <p v-if="errors.shortDescription" class="mt-1 text-sm text-red-600">{{ errors.shortDescription
                            }}</p>
                    </div>

                    <!-- Detailed description -->
                    <div>
                        <label class="block text-sm font-medium text-gray-700 mb-2">
                            Please explain your issue or question in detail. Don't forget to add attachments!
                        </label>
                        <textarea v-model="form.detailedDescription" required rows="6"
                            class="w-full px-4 py-2 border border-gray-300 rounded focus:ring-2 focus:ring-blue-500 focus:border-transparent outline-none resize-none"
                            placeholder="If you're reporting an error message, please paste it here."></textarea>
                    </div>

                    <!-- Attachments -->
                    <div>
                        <label class="block text-sm font-medium text-gray-700 mb-2">
                            Attachments
                        </label>
                        <div
                            class="border-2 border-dashed border-gray-300 rounded-lg p-6 text-center hover:border-blue-400 transition-colors">
                            <input type="file" multiple @change="handleFileUpload" class="hidden" id="fileInput" />
                            <label for="fileInput" class="cursor-pointer">
                                <span class="text-blue-600 hover:text-blue-700 font-medium">Add file</span>
                                <span class="text-gray-600"> or drop files here</span>
                            </label>
                        </div>

                        <!-- Lista file allegati -->
                        <div v-if="attachments.length > 0" class="mt-4 space-y-2">
                            <div v-for="(attachment, index) in attachments" :key="index"
                                class="flex items-center justify-between bg-gray-50 px-4 py-2 rounded">
                                <div class="flex items-center space-x-3">
                                    <span class="text-2xl">📎</span>
                                    <div>
                                        <p class="text-sm font-medium text-gray-700">{{ attachment.name }}</p>
                                        <p class="text-xs text-gray-500">{{ attachment.size }}</p>
                                    </div>
                                </div>
                                <button type="button" @click="removeAttachment(index)"
                                    class="text-red-600 hover:text-red-800 text-sm font-medium">
                                    Rimuovi
                                </button>
                            </div>
                        </div>
                    </div>

                    <!-- Submit button -->
                    <div class="flex justify-center pt-4">
                        <button type="button" @click="handleSubmit" :disabled="!isFormValid || isSubmitting"
                            class="px-8 py-3 bg-blue-600 text-white rounded-full font-medium hover:bg-blue-700 disabled:bg-gray-300 disabled:cursor-not-allowed transition-colors">
                            {{ isSubmitting ? 'Invio in corso...' : 'Submit' }}
                        </button>
                    </div>
                </div>
            </div>
        </div>
    </div>
</template>

<script>
export default {
    name: 'WeTransferSupportForm',

    data() {
        return {
            // Dati del form
            form: {
                email: '',
                weTransferEmail: '',
                topic: '',
                version: '',
                shortDescription: '',
                detailedDescription: ''
            },

            // File allegati
            attachments: [],

            // Opzioni per i dropdown
            topics: [
                'Problemi tecnici',
                'Domande sull\'account',
                'Pagamenti e fatturazione',
                'Funzionalità del prodotto',
                'Sicurezza e privacy',
                'Altro'
            ],

            versions: [
                'WeTransfer Web',
                'WeTransfer iOS',
                'WeTransfer Android',
                'WeTransfer Desktop',
                'Non so'
            ],

            // Stati dell'interfaccia
            isSubmitting: false,
            submitSuccess: false,
            errors: {}
        };
    },

    computed: {
        // Verifica se il form è valido
        isFormValid() {
            return this.form.email &&
                this.form.weTransferEmail &&
                this.form.topic &&
                this.form.version &&
                this.form.shortDescription &&
                this.form.detailedDescription;
        }
    },

    methods: {
        // Gestisce il caricamento dei file
        handleFileUpload(event) {
            const files = Array.from(event.target.files);

            files.forEach(file => {
                // Limita la dimensione del file a 10MB
                if (file.size <= 10 * 1024 * 1024) {
                    this.attachments.push({
                        name: file.name,
                        size: this.formatFileSize(file.size),
                        file: file
                    });
                } else {
                    alert(`Il file ${file.name} è troppo grande (max 10MB)`);
                }
            });

            // Reset input file
            event.target.value = '';
        },

        // Rimuove un allegato
        removeAttachment(index) {
            this.attachments.splice(index, 1);
        },

        // Formatta la dimensione del file
        formatFileSize(bytes) {
            if (bytes === 0) return '0 Bytes';
            const k = 1024;
            const sizes = ['Bytes', 'KB', 'MB'];
            const i = Math.floor(Math.log(bytes) / Math.log(k));
            return Math.round(bytes / Math.pow(k, i) * 100) / 100 + ' ' + sizes[i];
        },

        // Valida il form
        validateForm() {
            this.errors = {};

            // Validazione email
            const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
            if (!emailRegex.test(this.form.email)) {
                this.errors.email = 'Inserisci un indirizzo email valido';
            }
            if (!emailRegex.test(this.form.weTransferEmail)) {
                this.errors.weTransferEmail = 'Inserisci un indirizzo email valido';
            }

            // Validazione descrizione breve (max 10 parole)
            const wordCount = this.form.shortDescription.trim().split(/\s+/).length;
            if (wordCount > 10) {
                this.errors.shortDescription = 'La descrizione breve deve contenere massimo 10 parole';
            }

            return Object.keys(this.errors).length === 0;
        },

        // Gestisce l'invio del form
        async handleSubmit() {
            if (!this.validateForm()) {
                return;
            }

            this.isSubmitting = true;

            // Simulazione invio dati
            try {
                // In produzione, qui invieresti i dati al server
                await new Promise(resolve => setTimeout(resolve, 1500));

                console.log('Dati form:', this.form);
                console.log('Allegati:', this.attachments);

                this.submitSuccess = true;
                this.resetForm();

                // Nascondi messaggio di successo dopo 3 secondi
                setTimeout(() => {
                    this.submitSuccess = false;
                }, 3000);

            } catch (error) {
                alert('Si è verificato un errore durante l\'invio. Riprova.');
            } finally {
                this.isSubmitting = false;
            }
        },

        // Reset del form
        resetForm() {
            this.form = {
                email: '',
                weTransferEmail: '',
                topic: '',
                version: '',
                shortDescription: '',
                detailedDescription: ''
            };
            this.attachments = [];
            this.errors = {};
        }
    }
};
</script>

<style scoped>
/* Stili personalizzati aggiuntivi se necessari */
/* Tailwind CSS gestisce già la maggior parte dello styling */

/* Animazione per il messaggio di successo */
@keyframes slideIn {
    from {
        opacity: 0;
        transform: translateY(-10px);
    }

    to {
        opacity: 1;
        transform: translateY(0);
    }
}

.bg-green-50 {
    animation: slideIn 0.3s ease-out;
}

/* Miglioramento hover per l'area di upload */
input[type="file"]+label:hover {
    cursor: pointer;
}

/* Focus personalizzato per accessibilità */
input:focus,
select:focus,
textarea:focus {
    box-shadow: 0 0 0 3px rgba(59, 130, 246, 0.1);
}

/* Transizioni smooth */
button,
input,
select,
textarea {
    transition: all 0.2s ease;
}
</style>