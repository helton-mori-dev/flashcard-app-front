<script setup lang="ts">
import { ref } from 'vue'
import { useRouter } from 'vue-router'
import { useMutation } from '@vue/apollo-composable'
import LOGIN_USER from '@/graphql/loginUser.mutation.gql'
import type { FormErrors } from '@/types/errors'

const router = useRouter()

const email = ref<string>('')
const password = ref<string>('')

const errors = ref<FormErrors>({})

// Função para validar o campo e-mail
const validateEmail = (): string | undefined => {
  const emailPattern = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  if (!email.value.trim()) {
    return 'Please enter your email'
  } else if (!emailPattern.test(email.value)) {
    return 'Please enter a valid email address'
  }
  return undefined
}

// Função para validar o campo password
const validatePassword = (): string | undefined => {
  return password.value.length < 6 ? 'Your password must be at least 6 characters' : undefined
}

// Função para validar todo o formulário
const validateForm = (): boolean => {
  errors.value = {
    email: validateEmail(),
    password: validatePassword(),
  }
  // Verifica se não há erro para cada campo
  return Object.keys(errors.value).every((key) => !errors.value[key as keyof FormErrors])
}

// Configurando a mutation do login
const { mutate: loginUser, onDone, onError } = useMutation(LOGIN_USER)

// Função chamada quando o formulário é enviado
const sendForm = (event: Event): void => {
  event.preventDefault()

  if (validateForm()) {
    const userData = {
      email: email.value,
      password: password.value,
    }

    loginUser({ data: userData })

    // Em caso de sucesso na autenticação, redireciona para a página Home
    onDone((response) => {
      // Supondo que a resposta contenha um token para indicar sucesso na autenticação
      if (response.data.loginUser && response.data.loginUser.token) {
        // Redireciona para a rota "Home"
        router.push({ name: 'Home' })
      } else {
        // Em caso de erro, atribui uma mensagem de erro apropriada
        errors.value.email = 'Invalid credentials'
      }
    })

    onError((error) => {
      console.error('Error during login', error)
      errors.value.email = 'Login failed. Please try again.'
    })
  }
}
</script>

<template>
  <section
    class="login flex flex-col justify-center items-center container w-24rem max-w-sm mx-auto"
  >
    <form @submit="sendForm" class="w-full">
      <div class="login__label text-left w-full">
        <h1 class="text-2xl font-bold mb-8">Sign In</h1>
      </div>
      <span class="form__field">
        <transition name="error">
          <span v-if="errors.email" class="form__error">{{ errors.email }}</span>
        </transition>
        <input v-model="email" type="email" placeholder="Email address" class="form__input mb-8" />
      </span>
      <span class="form__field">
        <transition name="error">
          <span v-if="errors.password" class="form__error">{{ errors.password }}</span>
        </transition>
        <input v-model="password" type="password" placeholder="Password" class="form__input mb-8" />
      </span>
      <button
        type="submit"
        class="rounded-md w-full h-12 bg-defaultBlue hover:bg-lightBlue text-white transition-all"
      >
        Sign In
      </button>
    </form>
  </section>
</template>

<style scoped>
.error-enter-active,
.error-leave-active {
  transition: 0.3s all ease;
}
.error-enter-from,
.error-leave-to {
  opacity: 0;
}
</style>
