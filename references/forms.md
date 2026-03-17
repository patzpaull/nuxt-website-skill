# Form Patterns: vee-validate + Zod

All forms on this site use the same stack: **Zod** for schema definition, **`@vee-validate/zod`** to bridge to vee-validate, and **shadcn-nuxt** `Form*` components for the UI layer.

---

## The Standard Form Pattern

### 1. Define the Zod Schema

```typescript
import { z } from 'zod'
import { toTypedSchema } from '@vee-validate/zod'

const formSchema = toTypedSchema(
  z.object({
    fullname: z.string().min(2, 'Name must be at least 2 characters').max(50),
    phone:    z.string().max(10, 'Phone number too long'),
    service:  z.string({ required_error: 'Please select a service' }),
    message:  z.string().optional(),
  })
)
```

### 2. Initialize vee-validate

```typescript
import { useForm } from 'vee-validate'
import { toast } from 'vue-sonner'

const { handleSubmit, resetForm } = useForm({
  validationSchema: formSchema,
})
```

### 3. Write the Typed Submission Handler

```typescript
const onSubmit = handleSubmit(async (values) => {
  // values is fully typed from the Zod schema
  const { status } = await useFetch('/api/slack', {
    method: 'POST',
    body: {
      fullname: values.fullname,
      phone: values.phone,
      service: values.service,
      message: values.message,
    },
  })

  if (status.value === 'success') {
    resetForm()
    toast.success('Your request has been received. We\'ll be in touch soon.')
  } else {
    toast.error('Something went wrong. Please try again.')
  }
})
```

### 4. Wire the Template

```vue
<form @submit="onSubmit">
  <!-- Text input -->
  <FormField v-slot="{ componentField }" name="fullname">
    <FormItem class="mb-6">
      <FormLabel>Full Name</FormLabel>
      <FormControl>
        <Input
          type="text"
          placeholder="Enter your full name"
          v-bind="componentField"
        />
      </FormControl>
      <FormMessage />
    </FormItem>
  </FormField>

  <!-- Select dropdown -->
  <FormField v-slot="{ componentField }" name="service">
    <FormItem class="mb-6">
      <FormLabel>Service</FormLabel>
      <Select v-bind="componentField">
        <FormControl>
          <SelectTrigger class="w-full">
            <SelectValue placeholder="Select a service" />
          </SelectTrigger>
        </FormControl>
        <SelectContent>
          <SelectGroup>
            <SelectItem value="Site Survey">Free AC Size Check</SelectItem>
            <SelectItem value="Consultation">I need more explanation</SelectItem>
          </SelectGroup>
        </SelectContent>
      </Select>
      <FormMessage />
    </FormItem>
  </FormField>

  <!-- Textarea -->
  <FormField v-slot="{ componentField }" name="message">
    <FormItem class="mb-6">
      <FormLabel>Message <span class="text-muted-foreground">(optional)</span></FormLabel>
      <FormControl>
        <Textarea
          placeholder="Any additional details..."
          v-bind="componentField"
        />
      </FormControl>
      <FormMessage />
    </FormItem>
  </FormField>

  <Button type="submit" class="w-full">Submit</Button>
</form>
```

---

## Form in a Dialog (Modal Form Pattern)

When the form lives inside a `Dialog`, the pattern is identical — just wrap it:

```vue
<Dialog>
  <DialogTrigger as-child>
    <Button>Open Form</Button>
  </DialogTrigger>

  <DialogContent class="sm:max-w-lg">
    <DialogHeader>
      <DialogTitle>Request a Callback</DialogTitle>
      <DialogDescription>Fill in your details and we'll call you back.</DialogDescription>
    </DialogHeader>

    <form @submit="onSubmit">
      <!-- FormField blocks -->
    </form>

    <!-- Note: Button is inside <form> with type="submit", not in DialogFooter separately -->
  </DialogContent>
</Dialog>
```

---

## Loading State on Submission

Track the `pending` state from `useFetch` to disable the button during submission:

```typescript
const isSubmitting = ref(false)

const onSubmit = handleSubmit(async (values) => {
  isSubmitting.value = true
  try {
    const { status } = await useFetch('/api/slack', {
      method: 'POST',
      body: values,
    })
    if (status.value === 'success') {
      resetForm()
      toast.success('Sent!')
    } else {
      toast.error('Something went wrong.')
    }
  } finally {
    isSubmitting.value = false
  }
})
```

```vue
<Button type="submit" :disabled="isSubmitting">
  <span v-if="isSubmitting">Sending...</span>
  <span v-else>Submit</span>
</Button>
```

---

## Time-Based Conditional Form Display

Business-hours logic for forms that should only be available during operating hours:

```typescript
// Reusable helper — put inline in the component, not a composable (one-off usage)
const isTimeBetween = (startHour: number, endHour: number): boolean => {
  const current = new Date().getHours()
  if (startHour < endHour) return current >= startHour && current < endHour
  // handles midnight wrap-around: e.g. 20 to 8
  return current >= startHour || current < endHour
}

const isOpenNow = computed(() => isTimeBetween(8, 20)) // 8 AM – 8 PM
```

```vue
<template>
  <div v-if="isOpenNow">
    <form @submit="onSubmit"><!-- fields --></form>
  </div>
  <div v-else>
    <p>Our office is currently closed. Operating hours: 8 AM – 8 PM.</p>
  </div>
</template>
```

---

## Toast Notifications (vue-sonner)

Import `Toaster` once in the **layout** (`layouts/default.vue` or `app.vue`), not in every component:

```vue
<!-- layouts/default.vue -->
<template>
  <div>
    <app-header />
    <main><slot /></main>
    <app-footer />
    <Toaster rich-colors position="bottom-right" />
  </div>
</template>

<script setup lang="ts">
import { Toaster } from 'vue-sonner'
import 'vue-sonner/style.css'
</script>
```

Use in any component without importing:

```typescript
import { toast } from 'vue-sonner'

toast.success('Message sent!')
toast.error('Something went wrong.')
toast.info('Did you know...?')
```

---

## Zod Schema Patterns

### Required string with custom messages

```typescript
z.string({ required_error: 'Name is required' }).min(2, 'Too short').max(50, 'Too long')
```

### Optional field

```typescript
z.string().optional()
// or with empty string allowed:
z.string().optional().or(z.literal(''))
```

### Enum from fixed list

```typescript
z.enum(['Subscription', 'One-shot', 'Corporate'], {
  required_error: 'Please select a plan',
})
```

### Phone number (Tanzanian format)

```typescript
z.string()
  .min(9, 'Phone number too short')
  .max(10, 'Phone number too long')
  .regex(/^0[67]\d{8}$/, 'Invalid phone number format')
```

---

## Required Imports Checklist

```typescript
// Schema
import { z } from 'zod'
import { toTypedSchema } from '@vee-validate/zod'

// Form state
import { useForm } from 'vee-validate'

// UI components (shadcn-nuxt — from @/components/ui/*)
import { Button } from '@/components/ui/button'
import { Input } from '@/components/ui/input'
import { Textarea } from '@/components/ui/textarea'
import { FormField, FormItem, FormLabel, FormControl, FormMessage } from '@/components/ui/form'
import { Select, SelectContent, SelectGroup, SelectItem, SelectTrigger, SelectValue } from '@/components/ui/select'

// Dialog (when form is in a modal)
import { Dialog, DialogContent, DialogDescription, DialogHeader, DialogTitle, DialogTrigger } from '@/components/ui/dialog'

// Toast
import { toast } from 'vue-sonner'
```

**Note:** `useFetch`, `ref`, `computed`, `useRouter` are auto-imported by Nuxt — do not import them manually.
