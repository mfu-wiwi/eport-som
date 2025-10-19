# LecturerList Component

A reusable Vue component for displaying and managing a list of lecturers with filtering, search, and action capabilities.

## Features

✅ **Lecturer Filtering**: Automatically filters users to show only lecturers
✅ **Search Functionality**: Search by name or email
✅ **Status Filter**: Filter by active/inactive status
✅ **Add Member Button**: Customizable add member functionality
✅ **Action Buttons**: View, Edit, Toggle Status, Delete
✅ **Loading States**: Skeleton loading animation
✅ **Empty State**: User-friendly empty state message
✅ **Responsive Design**: Mobile-friendly layout
✅ **Avatar Support**: Automatic fallback avatars
✅ **Auto-load or External Data**: Can fetch data automatically or receive external data

## Props

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| `title` | `string` | `"Lecturers"` | Title displayed in the header |
| `subtitle` | `string` | `"Manage lecturer members"` | Subtitle text below the title |
| `showAddButton` | `boolean` | `true` | Show/hide the "Add Member" button |
| `showEditButton` | `boolean` | `true` | Show/hide edit action buttons |
| `showToggleButton` | `boolean` | `true` | Show/hide activate/deactivate buttons |
| `showDeleteButton` | `boolean` | `true` | Show/hide delete action buttons |
| `autoLoad` | `boolean` | `true` | Automatically fetch lecturers from Firestore |
| `externalLecturers` | `Lecturer[]` | `undefined` | Pass external lecturer data instead of auto-loading |

## Events

| Event | Payload | Description |
|-------|---------|-------------|
| `add-member` | `void` | Emitted when "Add Member" button is clicked |
| `view-details` | `Lecturer` | Emitted when view details button is clicked |
| `edit-lecturer` | `Lecturer` | Emitted when edit button is clicked |
| `toggle-status` | `Lecturer` | Emitted when activate/deactivate button is clicked |
| `delete-lecturer` | `Lecturer` | Emitted when delete button is clicked |
| `lecturers-loaded` | `Lecturer[]` | Emitted after lecturers are successfully loaded |

## Exposed Methods

The component exposes these methods via template refs:

- `fetchLecturers()`: Manually trigger a refresh of the lecturer list
- `lecturers`: Computed property with all lecturers
- `filteredLecturers`: Computed property with filtered lecturers

## Usage Examples

### Basic Usage (Auto-load from Firestore)

```vue
<template>
  <LecturerList 
    @add-member="handleAddMember"
    @view-details="handleViewDetails"
    @edit-lecturer="handleEditLecturer"
    @toggle-status="handleToggleStatus"
    @delete-lecturer="handleDeleteLecturer"
  />
</template>

<script setup lang="ts">
const handleAddMember = () => {
  console.log('Add member clicked')
  // Open add member modal
}

const handleViewDetails = (lecturer) => {
  console.log('View details:', lecturer)
  // Navigate to lecturer details page or open modal
}

const handleEditLecturer = (lecturer) => {
  console.log('Edit lecturer:', lecturer)
  // Open edit modal
}

const handleToggleStatus = (lecturer) => {
  console.log('Toggle status:', lecturer)
  // Toggle lecturer active status
}

const handleDeleteLecturer = (lecturer) => {
  console.log('Delete lecturer:', lecturer)
  // Show confirmation and delete
}
</script>
```

### Custom Configuration

```vue
<template>
  <LecturerList 
    title="Faculty Members"
    subtitle="School of Business Administration"
    :showAddButton="false"
    :showDeleteButton="false"
    @edit-lecturer="handleEdit"
  />
</template>
```

### With External Data (No Auto-load)

```vue
<template>
  <LecturerList 
    :autoLoad="false"
    :externalLecturers="myLecturers"
    @add-member="handleAddMember"
  />
</template>

<script setup lang="ts">
import { ref } from 'vue'

const myLecturers = ref([
  {
    email: 'john.doe@mfu.ac.th',
    displayName: 'John Doe',
    photoURL: 'https://example.com/photo.jpg',
    role: 'lecturer',
    isActive: true,
    createdAt: Timestamp.now()
  }
])
</script>
```

### Using Template Ref to Refresh List

```vue
<template>
  <div>
    <button @click="refreshList">Refresh Lecturers</button>
    <LecturerList ref="lecturerListRef" />
  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue'

const lecturerListRef = ref()

const refreshList = async () => {
  await lecturerListRef.value?.fetchLecturers()
  console.log('Lecturers refreshed')
}
</script>
```

### In a Faculty Page

```vue
<template>
  <div class="min-h-screen bg-gradient-to-br from-gray-50 to-gray-100 py-8">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <LecturerList 
        title="Accounting Faculty Lecturers"
        subtitle="Mae Fah Luang University - School of Management"
        @add-member="openAddModal"
        @view-details="navigateToDetails"
        @edit-lecturer="openEditModal"
        @toggle-status="toggleLecturerStatus"
        @delete-lecturer="confirmDeleteLecturer"
        @lecturers-loaded="onLecturersLoaded"
      />
      
      <!-- Add your modals here -->
    </div>
  </div>
</template>

<script setup lang="ts">
import { useAlert } from '~/composables/useAlert'

const { showAlert } = useAlert()

const openAddModal = () => {
  // Implementation
}

const navigateToDetails = (lecturer) => {
  navigateTo(`/lecturer/${lecturer.email}`)
}

const openEditModal = (lecturer) => {
  // Implementation
}

const toggleLecturerStatus = async (lecturer) => {
  // Implementation with Firestore update
  showAlert('success', 'Success', 'Status updated')
}

const confirmDeleteLecturer = (lecturer) => {
  // Implementation
}

const onLecturersLoaded = (lecturers) => {
  console.log(`Loaded ${lecturers.length} lecturers`)
}
</script>
```

## Data Structure

```typescript
interface Lecturer {
  email: string
  displayName: string | undefined
  photoURL: string | undefined
  role: 'lecturer'
  isActive: boolean
  createdAt: Timestamp
}
```

## Styling

The component uses Tailwind CSS with:
- Gradient backgrounds
- Smooth hover effects
- Color-coded status badges (Emerald for active, Red for inactive)
- Responsive design
- Loading skeletons
- Tooltip on action buttons

## Notes

- The component automatically filters users from Firestore to show only those with `role: 'lecturer'`
- Avatar fallback uses the lecturer's name with emerald background (#10B981)
- All action buttons emit events - parent component must handle the actual logic
- Search is case-insensitive and searches both name and email
- The component maintains its own internal search/filter state

## Integration with Existing Pages

You can now replace the user list sections in your admin/faculty pages with this component. Just remember to:

1. Handle the emitted events in your parent component
2. Implement modals/confirmations as needed
3. Update Firestore data through the event handlers
4. Refresh the list after data changes (if using autoLoad)
