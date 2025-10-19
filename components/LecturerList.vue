<template>
  <div class="bg-gradient-to-br from-gray-50 to-gray-100">
    <!-- Header with gradient background -->
    <div class="flex justify-between items-center mb-8 bg-white bg-opacity-95 p-8 rounded-xl shadow-lg border border-gray-100">
      <div>
        <h2 class="text-2xl font-bold bg-gradient-to-r from-indigo-600 to-blue-600 bg-clip-text text-transparent">
          {{ title }}
        </h2>
        <p class="text-gray-600 mt-1 text-sm">{{ subtitle }}</p>
      </div>
      <div class="flex items-center gap-4">
        <div v-if="initialLoading" class="bg-gray-100 px-6 py-2.5 rounded-lg animate-pulse">
          <div class="h-6 bg-gray-200 rounded w-24"></div>
        </div>
        <div v-else class="bg-indigo-50 text-indigo-700 px-6 py-2.5 rounded-lg font-medium border border-indigo-100 shadow-sm flex items-center gap-2">
          <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5" fill="none" viewBox="0 0 24 24" stroke="currentColor">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17 20h5v-2a3 3 0 00-5.356-1.857M17 20H7m10 0v-2c0-.656-.126-1.283-.356-1.857M7 20H2v-2a3 3 0 015.356-1.857M7 20v-2c0-.656.126-1.283.356-1.857m0 0a5.002 5.002 0 019.288 0M15 7a3 3 0 11-6 0 3 3 0 016 0zm6 3a2 2 0 11-4 0 2 2 0 014 0zM7 10a2 2 0 11-4 0 2 2 0 014 0z" />
          </svg>
          {{ filteredLecturers.length }} {{ filteredLecturers.length === 1 ? 'lecturer' : 'lecturers' }}
        </div>
        <!-- Add Member Button -->
        <button
          v-if="showAddButton"
          @click="$emit('add-member')"
          class="px-6 py-2.5 bg-indigo-600 text-white rounded-lg hover:bg-indigo-700 transition-all duration-200 shadow-sm hover:shadow-md flex items-center gap-2 font-medium"
        >
          <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5" fill="none" viewBox="0 0 24 24" stroke="currentColor">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 4v16m8-8H4" />
          </svg>
          Add Member
        </button>
      </div>
    </div>

    <!-- Search and Filter with glass effect -->
    <div class="bg-white bg-opacity-95 p-8 rounded-xl shadow-lg mb-8 border border-gray-100 backdrop-blur-sm">
      <div class="flex flex-col sm:flex-row gap-6">
        <div class="flex-1">
          <label for="lecturer-search" class="block text-sm font-medium text-gray-700 mb-2">Search Lecturers</label>
          <div class="relative">
            <div class="absolute inset-y-0 left-0 pl-4 flex items-center pointer-events-none">
              <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5 text-indigo-500" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M21 21l-6-6m2-5a7 7 0 11-14 0 7 7 0 0114 0z" />
              </svg>
            </div>
            <input 
              id="lecturer-search"
              v-model="searchQuery"
              type="text"
              placeholder="Search by name or email..."
              class="w-full pl-12 pr-4 py-3 border border-gray-200 rounded-lg focus:ring-2 focus:ring-indigo-500 focus:border-indigo-500 transition-all duration-200 shadow-sm hover:border-gray-300"
            />
          </div>
        </div>
        <div class="sm:w-72">
          <label for="status-filter" class="block text-sm font-medium text-gray-700 mb-2">Filter by Status</label>
          <div class="relative">
            <div class="absolute inset-y-0 left-0 pl-4 flex items-center pointer-events-none">
              <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5 text-indigo-500" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12l2 2 4-4m6 2a9 9 0 11-18 0 9 9 0 0118 0z" />
              </svg>
            </div>
            <select 
              id="status-filter"
              v-model="statusFilter"
              class="w-full pl-12 pr-10 py-3 border border-gray-200 rounded-lg focus:ring-2 focus:ring-indigo-500 focus:border-indigo-500 appearance-none transition-all duration-200 shadow-sm hover:border-gray-300 bg-white cursor-pointer"
            >
              <option value="">All Status</option>
              <option value="active">Active</option>
              <option value="inactive">Inactive</option>
            </select>
            <div class="absolute inset-y-0 right-0 flex items-center px-3 pointer-events-none">
              <svg class="h-4 w-4 text-indigo-500" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7" />
              </svg>
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- Lecturers Table with improved design -->
    <div class="bg-white bg-opacity-95 rounded-xl shadow-lg overflow-hidden border border-gray-100">
      <div class="overflow-x-auto">
        <table class="min-w-full divide-y divide-gray-200">
          <thead>
            <tr class="bg-gray-50 border-b border-gray-200">
              <th scope="col" class="px-6 py-4 text-left text-xs font-semibold text-gray-600 uppercase tracking-wider">Lecturer</th>
              <th scope="col" class="px-6 py-4 text-left text-xs font-semibold text-gray-600 uppercase tracking-wider">Email</th>
              <th scope="col" class="px-6 py-4 text-left text-xs font-semibold text-gray-600 uppercase tracking-wider">Role</th>
              <th scope="col" class="px-6 py-4 text-left text-xs font-semibold text-gray-600 uppercase tracking-wider">Status</th>
              <th scope="col" class="px-6 py-4 text-right text-xs font-semibold text-gray-600 uppercase tracking-wider">Actions</th>
            </tr>
          </thead>
          <tbody class="bg-white divide-y divide-gray-200">
            <!-- Loading skeleton rows -->
            <tr v-if="initialLoading || isLoading" v-for="i in 5" :key="i" class="animate-pulse">
              <td class="px-6 py-5 whitespace-nowrap">
                <div class="flex items-center">
                  <div class="w-12 h-12 rounded-full bg-gray-200 mr-4"></div>
                  <div>
                    <div class="h-4 bg-gray-200 rounded w-32 mb-2"></div>
                    <div class="h-3 bg-gray-200 rounded w-24"></div>
                  </div>
                </div>
              </td>
              <td class="px-6 py-5 whitespace-nowrap">
                <div class="h-4 bg-gray-200 rounded w-48 mb-1"></div>
                <div class="h-3 bg-gray-200 rounded w-20"></div>
              </td>
              <td class="px-6 py-5 whitespace-nowrap">
                <div class="h-6 bg-gray-200 rounded w-16"></div>
              </td>
              <td class="px-6 py-5 whitespace-nowrap">
                <div class="h-6 bg-gray-200 rounded w-16"></div>
              </td>
              <td class="px-6 py-5 whitespace-nowrap text-right">
                <div class="flex items-center justify-end space-x-3">
                  <div class="w-8 h-8 bg-gray-200 rounded"></div>
                  <div class="w-8 h-8 bg-gray-200 rounded"></div>
                  <div class="w-8 h-8 bg-gray-200 rounded"></div>
                </div>
              </td>
            </tr>
            <!-- Actual lecturer rows -->
            <tr v-else-if="!initialLoading && !isLoading" v-for="lecturer in filteredLecturers" :key="lecturer.email" class="hover:bg-gray-50 transition-colors duration-150">
              <td class="px-6 py-5 whitespace-nowrap">
                <div class="flex items-center">
                  <div class="relative">
                    <img 
                      :src="getUserPhotoURL(lecturer)"
                      :alt="lecturer.displayName || 'Lecturer'"
                      class="h-12 w-12 rounded-full object-cover ring-4 ring-gray-100"
                      loading="lazy"
                      @error="handleImageError"
                    />
                    <span 
                      class="absolute bottom-0 right-0 h-3.5 w-3.5 rounded-full border-2 border-white"
                      :class="lecturer.isActive ? 'bg-emerald-500' : 'bg-gray-400'"
                    ></span>
                  </div>
                  <div class="ml-4">
                    <div class="text-sm font-semibold text-gray-900">
                      {{ lecturer.displayName || 'No Name' }}
                    </div>
                    <div class="text-xs text-gray-500 mt-0.5">
                      Added {{ lecturer.createdAt?.toDate().toLocaleDateString('en-GB', { day: 'numeric', month: 'short', year: 'numeric' }) || 'N/A' }}
                    </div>
                  </div>
                </div>
              </td>
              <td class="px-6 py-5 whitespace-nowrap">
                <div class="text-sm text-gray-900">{{ lecturer.email }}</div>
                <div class="text-xs text-gray-500 mt-0.5">@mfu.ac.th</div>
              </td>
              <td class="px-6 py-5 whitespace-nowrap">
                <span 
                  class="px-3 py-1.5 inline-flex text-xs leading-5 font-semibold rounded-lg items-center justify-center shadow-sm bg-emerald-50 text-emerald-700 ring-1 ring-emerald-200"
                >
                  <span class="w-1.5 h-1.5 rounded-full mr-1.5 bg-emerald-500"></span>
                  Lecturer
                </span>
              </td>
              <td class="px-6 py-5 whitespace-nowrap">
                <span 
                  class="px-3 py-1.5 inline-flex text-xs leading-5 font-semibold rounded-lg items-center justify-center shadow-sm"
                  :class="lecturer.isActive ? 'bg-emerald-50 text-emerald-700 ring-1 ring-emerald-200' : 'bg-red-50 text-red-700 ring-1 ring-red-200'"
                >
                  <span class="w-1.5 h-1.5 rounded-full mr-1.5"
                    :class="lecturer.isActive ? 'bg-emerald-500' : 'bg-red-500'"
                  ></span>
                  {{ lecturer.isActive ? 'Active' : 'Inactive' }}
                </span>
              </td>
              <td class="px-6 py-5 whitespace-nowrap text-right text-sm font-medium">
                <div class="flex items-center justify-end space-x-3">
                  <button
                    @click="$emit('view-details', lecturer)"
                    class="p-2 text-blue-600 bg-blue-50 hover:bg-blue-100 border border-blue-200 rounded-lg transition-all duration-200 group relative shadow-sm hover:shadow-md"
                    title="View Details"
                  >
                    <svg xmlns="http://www.w3.org/2000/svg" class="h-4 w-4" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                      <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 12a3 3 0 11-6 0 3 3 0 016 0z" />
                      <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M2.458 12C3.732 7.943 7.523 5 12 5c4.478 0 8.268 2.943 9.542 7-1.274 4.057-5.064 7-9.542 7-4.477 0-8.268-2.943-9.542-7z" />
                    </svg>
                    <span class="absolute -top-10 left-1/2 -translate-x-1/2 px-2 py-1 bg-gray-900 text-white text-xs rounded-lg shadow-lg opacity-0 group-hover:opacity-100 transition-opacity duration-200 whitespace-nowrap z-50">
                      View Details
                    </span>
                  </button>
                  <button
                    v-if="showEditButton"
                    @click="$emit('edit-lecturer', lecturer)"
                    class="p-2 text-indigo-600 bg-indigo-50 hover:bg-indigo-100 border border-indigo-200 rounded-lg transition-all duration-200 group relative shadow-sm hover:shadow-md"
                    title="Edit Lecturer"
                  >
                    <svg xmlns="http://www.w3.org/2000/svg" class="h-4 w-4" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                      <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M11 5H6a2 2 0 00-2 2v11a2 2 0 002 2h11a2 2 0 002-2v-5m-1.414-9.414a2 2 0 112.828 2.828L11.828 15H9v-2.828l8.586-8.586z" />
                    </svg>
                    <span class="absolute -top-10 left-1/2 -translate-x-1/2 px-2 py-1 bg-gray-900 text-white text-xs rounded-lg shadow-lg opacity-0 group-hover:opacity-100 transition-opacity duration-200 whitespace-nowrap z-50">
                      Edit Lecturer
                    </span>
                  </button>
                  <button
                    v-if="showToggleButton"
                    @click="$emit('toggle-status', lecturer)"
                    :class="lecturer.isActive 
                      ? 'p-2 text-red-600 bg-red-50 hover:bg-red-100 border border-red-200 rounded-lg transition-all duration-200 group relative shadow-sm hover:shadow-md' 
                      : 'p-2 text-emerald-600 bg-emerald-50 hover:bg-emerald-100 border border-emerald-200 rounded-lg transition-all duration-200 group relative shadow-sm hover:shadow-md'"
                    :title="lecturer.isActive ? 'Deactivate Lecturer' : 'Activate Lecturer'"
                  >
                    <svg xmlns="http://www.w3.org/2000/svg" class="h-4 w-4" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                      <path v-if="lecturer.isActive" stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M18.364 18.364A9 9 0 005.636 5.636m12.728 12.728A9 9 0 015.636 5.636m12.728 12.728L5.636 5.636" />
                      <path v-else stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12l2 2 4-4m6 2a9 9 0 11-18 0 9 9 0 0118 0z" />
                    </svg>
                    <span class="absolute -top-10 left-1/2 -translate-x-1/2 px-2 py-1 bg-gray-900 text-white text-xs rounded-lg shadow-lg opacity-0 group-hover:opacity-100 transition-opacity duration-200 whitespace-nowrap z-50">
                      {{ lecturer.isActive ? 'Deactivate' : 'Activate' }}
                    </span>
                  </button>
                  <button
                    v-if="showDeleteButton"
                    @click="$emit('delete-lecturer', lecturer)"
                    class="p-2 text-red-600 bg-red-50 hover:bg-red-100 border border-red-200 rounded-lg transition-all duration-200 group relative shadow-sm hover:shadow-md"
                    title="Remove Lecturer"
                  >
                    <svg xmlns="http://www.w3.org/2000/svg" class="h-4 w-4" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                      <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 7l-.867 12.142A2 2 0 0116.138 21H7.862a2 2 0 01-1.995-1.858L5 7m5 4v6m4-6v6m1-10V4a1 1 0 00-1-1h-4a1 1 0 00-1 1v3M4 7h16" />
                    </svg>
                    <span class="absolute -top-10 left-1/2 -translate-x-1/2 px-2 py-1 bg-gray-900 text-white text-xs rounded-lg shadow-lg opacity-0 group-hover:opacity-100 transition-opacity duration-200 whitespace-nowrap z-50">
                      Remove Lecturer
                    </span>
                  </button>
                </div>
              </td>
            </tr>
            <!-- Empty state -->
            <tr v-else-if="!initialLoading && !isLoading && filteredLecturers.length === 0">
              <td colspan="5" class="px-6 py-12 text-center">
                <svg class="mx-auto h-12 w-12 text-gray-400" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17 20h5v-2a3 3 0 00-5.356-1.857M17 20H7m10 0v-2c0-.656-.126-1.283-.356-1.857M7 20H2v-2a3 3 0 015.356-1.857M7 20v-2c0-.656.126-1.283.356-1.857m0 0a5.002 5.002 0 019.288 0M15 7a3 3 0 11-6 0 3 3 0 016 0zm6 3a2 2 0 11-4 0 2 2 0 014 0zM7 10a2 2 0 11-4 0 2 2 0 014 0z" />
                </svg>
                <h3 class="mt-2 text-sm font-medium text-gray-900">No lecturers found</h3>
                <p class="mt-1 text-sm text-gray-500">Try adjusting your search or filter criteria.</p>
              </td>
            </tr>
          </tbody>
        </table>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, computed, watch } from 'vue'
import { getFirestore, collection, getDocs } from 'firebase/firestore'
import { Timestamp } from 'firebase/firestore'

interface Lecturer {
  email: string
  displayName: string | undefined
  photoURL: string | undefined
  role: 'lecturer'
  isActive: boolean
  createdAt: Timestamp
}

interface Props {
  title?: string
  subtitle?: string
  showAddButton?: boolean
  showEditButton?: boolean
  showToggleButton?: boolean
  showDeleteButton?: boolean
  autoLoad?: boolean
  externalLecturers?: Lecturer[]
}

const props = withDefaults(defineProps<Props>(), {
  title: 'Lecturers',
  subtitle: 'Manage lecturer members',
  showAddButton: true,
  showEditButton: true,
  showToggleButton: true,
  showDeleteButton: true,
  autoLoad: true,
  externalLecturers: undefined
})

// Emits
const emit = defineEmits<{
  (e: 'add-member'): void
  (e: 'view-details', lecturer: Lecturer): void
  (e: 'edit-lecturer', lecturer: Lecturer): void
  (e: 'toggle-status', lecturer: Lecturer): void
  (e: 'delete-lecturer', lecturer: Lecturer): void
  (e: 'lecturers-loaded', lecturers: Lecturer[]): void
}>()

const lecturers = ref<Lecturer[]>([])
const searchQuery = ref('')
const statusFilter = ref('')

// Initial loading state to prevent flash of empty content
const initialLoading = ref(true)
const isLoading = ref(false)

// Get standardized photo URL with fallback
const getUserPhotoURL = (lecturer: Lecturer): string => {
  // Priority 1: Lecturer's photoURL from Firestore
  if (lecturer.photoURL) {
    return lecturer.photoURL
  }
  // Priority 2: Generate fallback avatar with consistent styling
  const displayName = lecturer.displayName || 'Lecturer'
  return `https://ui-avatars.com/api/?name=${encodeURIComponent(displayName)}&background=10B981&color=ffffff&size=96`
}

// Handle image loading errors by falling back to generated avatar
const handleImageError = (event: Event) => {
  const img = event.target as HTMLImageElement
  const altText = img.alt || 'Lecturer'
  const fallbackURL = `https://ui-avatars.com/api/?name=${encodeURIComponent(altText)}&background=10B981&color=ffffff&size=96`
  
  // Only change if it's not already the fallback URL to prevent infinite loops
  if (img.src !== fallbackURL) {
    img.src = fallbackURL
  }
}

// Fetch lecturers on mount if autoLoad is true
onMounted(async () => {
  if (props.autoLoad) {
    await fetchLecturers()
  } else {
    initialLoading.value = false
  }
})

// Watch for external lecturers prop changes
watch(() => props.externalLecturers, (newLecturers) => {
  if (newLecturers) {
    lecturers.value = newLecturers
    initialLoading.value = false
  }
}, { immediate: true })

// Fetch all lecturers from Firestore
const fetchLecturers = async () => {
  try {
    isLoading.value = true
    const db = getFirestore()
    const usersCollection = collection(db, 'users')
    const querySnapshot = await getDocs(usersCollection)
    
    // Filter only lecturers
    const allUsers = querySnapshot.docs.map(doc => ({
      email: doc.id,
      ...doc.data()
    })) as Lecturer[]
    
    lecturers.value = allUsers.filter(user => user.role === 'lecturer')
    
    emit('lecturers-loaded', lecturers.value)
  } catch (error) {
    console.error('Error fetching lecturers:', error)
  } finally {
    isLoading.value = false
    initialLoading.value = false
  }
}

// Filter lecturers based on search query and status filter
const filteredLecturers = computed(() => {
  return lecturers.value.filter(lecturer => {
    const matchesSearch = 
      (lecturer.displayName?.toLowerCase().includes(searchQuery.value.toLowerCase()) || 
       lecturer.email.toLowerCase().includes(searchQuery.value.toLowerCase()))
    
    const matchesStatus = !statusFilter.value || 
      (statusFilter.value === 'active' && lecturer.isActive) ||
      (statusFilter.value === 'inactive' && !lecturer.isActive)
    
    return matchesSearch && matchesStatus
  })
})

// Expose method to refresh the list
defineExpose({
  fetchLecturers,
  lecturers: computed(() => lecturers.value),
  filteredLecturers
})
</script>
