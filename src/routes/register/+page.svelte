<script lang="ts">
  import { goto } from '$app/navigation';
  import { onMount } from 'svelte';
  let name = $state('');
  let email = $state('');
  let password = $state('');
  let confirmPassword = $state('');
  let termsAccepted = $state(false);
  let showPassword = $state(false);
  let showConfirmPassword = $state(false);
  let loading = $state(false);
  let error = $state('');
  let success = $state(false);
   
   onMount(() => {
    if (localStorage.getItem('token')) {
      goto('/admin');
    }
  });

  async function handleSubmit() {
    if (!name || !email || !password || !confirmPassword) {
      error = 'Please fill in all fields';
      return;
    }
 
    if (password !== confirmPassword) {
      error = 'Passwords do not match';
      return;
    }
 
    if (password.length < 8) {
      error = 'Password must be at least 8 characters long';
      return;
    }
 
    if (!termsAccepted) {
      error = 'Please accept the terms and conditions';
      return;
    }

    if (name && email && password && confirmPassword && password === confirmPassword && termsAccepted) {
      // Proceed with form submission
    }
 
    loading = true;
    error = '';
    success = false;
 
    try {
      const response = await fetch('/api/register', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ name, email, password, confirmPassword })
      });

      if (response.ok) {
        const data = await response.json();
        localStorage.setItem('token', data.token);
        goto('/admin');
      } else {
        // Handle error
      }
    } catch (error) {
      // Handle error
    }
  }
</script>

<div class="min-h-screen flex items-center justify-center bg-gradient-to-br from-slate-900 via-blue-900 to-indigo-900 dark:from-gray-50 dark:via-blue-50 dark:to-indigo-50 py-12 px-4 sm:px-6 lg:px-8">
  <div class="max-w-2xl w-full space-y-8 bg-slate-800/50 backdrop-blur-xl dark:bg-white/90 rounded-3xl p-8 shadow-2xl border border-slate-600/50 dark:border-gray-200/50">
    <div class="text-center">
      <div class="mx-auto h-16 w-16 bg-gradient-to-br from-green-500 to-emerald-600 dark:from-green-600 dark:to-emerald-700 rounded-2xl flex items-center justify-center shadow-lg">
        <svg class="h-8 w-8 text-white dark:text-gray-900" fill="none" stroke="currentColor" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M18 9v3m0 0v3m0-3h3m-3 0h-3m-2-5a4 4 0 11-8 0 4 4 0 018 0zM3 20a6 6 0 0112 0v1H3v-1z" />
        </svg>
      </div>
      <h2 class="mt-6 text-4xl font-bold text-white dark:text-gray-900">
        Create Account
      </h2>
      <p class="mt-2 text-slate-300 dark:text-gray-600 text-lg">
        Join us today and get started
      </p>
    </div>
    
    <div class="grid md:grid-cols-2 gap-8">
      <div class="space-y-6">
        <form onsubmit={handleSubmit} class="space-y-6">
          <div>
            <label for="name" class="block text-sm font-medium text-slate-300 dark:text-gray-600 mb-2">Full Name</label>
            <div class="relative">
              <div class="absolute inset-y-0 left-0 pl-3 flex items-center pointer-events-none">
                <svg class="h-5 w-5 text-slate-400 dark:text-gray-600" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M16 7a4 4 0 11-8 0 4 4 0 018 0zM12 14a7 7 0 00-7 7h14a7 7 0 00-7-7z" />
                </svg>
              </div>
              <input
                id="name"
                name="name"
                type="text"
                required
                class="w-full pl-10 pr-4 py-3 bg-slate-700/50 border border-slate-600 dark:bg-white/70 dark:border-gray-200 rounded-xl text-white dark:text-gray-900 placeholder-slate-400 dark:placeholder-gray-500 focus:outline-none focus:ring-2 focus:ring-slate-500 dark:focus:ring-slate-600 focus:border-transparent transition-all duration-200"
                placeholder="Enter your full name"
                bind:value={name}
              />
            </div>
          </div>

          <div>
            <label for="email-address" class="block text-sm font-medium text-slate-300 dark:text-gray-600 mb-2">Email Address</label>
            <div class="relative">
              <div class="absolute inset-y-0 left-0 pl-3 flex items-center pointer-events-none">
                <svg class="h-5 w-5 text-emerald-400 dark:text-emerald-600" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M16 12a4 4 0 10-8 0 4 4 0 008 0zm0 0v1.5a2.5 2.5 0 005 0V12a9 9 0 10-9 9m4.5-1.206a8.959 8.959 0 01-4.5 1.207" />
                </svg>
              </div>
              <input
                id="email-address"
                name="email"
                type="email"
                required
                class="w-full pl-10 pr-4 py-3 bg-slate-700/50 border border-slate-600 dark:bg-white/70 dark:border-gray-200 rounded-xl text-white dark:text-gray-900 placeholder-slate-400 dark:placeholder-gray-500 focus:outline-none focus:ring-2 focus:ring-emerald-500 dark:focus:ring-emerald-600 focus:border-transparent transition-all duration-200"
                placeholder="Enter your email"
                bind:value={email}
              />
            </div>
          </div>

          <div>
            <label for="password" class="block text-sm font-medium text-slate-300 dark:text-gray-600 mb-2">Password</label>
            <div class="relative">
              <div class="absolute inset-y-0 left-0 pl-3 flex items-center pointer-events-none">
                <svg class="h-5 w-5 text-emerald-400 dark:text-emerald-600" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 15v2m-6 4h12a2 2 0 002-2v-6a2 2 0 00-2-2H6a2 2 0 00-2 2v6a2 2 0 002 2zm10-10V7a4 4 0 00-8 0v4h8z" />
                </svg>
              </div>
              <input
                id="password"
                name="password"
                type={showPassword ? "text" : "password"}
                required
                class="w-full px-12 pr-12 py-3 bg-slate-700/50 border border-slate-600 dark:bg-white/70 dark:border-gray-200 rounded-xl text-white dark:text-gray-900 placeholder-slate-400 dark:placeholder-gray-500 focus:outline-none focus:ring-2 focus:ring-emerald-500 dark:focus:ring-emerald-600 focus:border-transparent transition-all duration-200"
                placeholder="Enter your password"
                bind:value={password}
              />
              <button type="button" class="absolute inset-y-0 right-0 pr-3 flex items-center" onclick={() => (showPassword = !showPassword)}>
                <svg class="h-5 w-5 text-slate-400 cursor-pointer {showPassword ? 'text-indigo-400' : 'text-slate-400'} hover:text-indigo-300 dark:hover:text-indigo-500" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  {#if showPassword}
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 12a3 3 0 11-6 0 3 3 0 016 0z" />
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M2.458 12C3.732 7.943 7.523 5 12 5c4.478 0 8.268 2.943 9.542 7-1.274 4.057-5.064 7-9.542 7-4.477 0-8.268-2.943-9.542-7z" />
                  {:else}
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13.875 18.825A10.05 10.05 0 0112 19c-4.478 0-8.268-2.943-9.543-7a9.97 9.97 0 011.563-3.029m5.858.908a3 3 0 114.243 4.243M9.878 9.878l4.242 4.242M9.878 9.878L3 3m6.878 6.878L21 21" />
                  {/if}
                </svg>
              </button>
            </div>
          </div>

          <div>
            <label for="confirm-password" class="block text-sm font-medium text-slate-300 dark:text-gray-600 mb-2">Confirm Password</label>
            <div class="relative">
              <div class="absolute inset-y-0 left-0 pl-3 flex items-center pointer-events-none">
                <svg class="h-5 w-5 text-emerald-400 dark:text-emerald-600" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12l2 2 4-4m6 2a9 9 0 11-18 0 9 9 0 0118 0z" />
                </svg>
              </div>
              <input
                id="confirm-password"
                name="confirm-password"
                type={showConfirmPassword ? "text" : "password"}
                required
                class="w-full px-12 pr-12 py-3 bg-slate-700/50 border border-slate-600 dark:bg-white/70 dark:border-gray-200 rounded-xl text-white dark:text-gray-900 placeholder-slate-400 dark:placeholder-gray-500 focus:outline-none focus:ring-2 focus:ring-emerald-500 dark:focus:ring-emerald-600 focus:border-transparent transition-all duration-200"
                placeholder="Confirm your password"
                bind:value={confirmPassword}
              />
              <button type="button" class="absolute inset-y-0 right-0 pr-3 flex items-center" onclick={() => (showConfirmPassword = !showConfirmPassword)}>
                <svg class="h-5 w-5 text-slate-400 cursor-pointer {showConfirmPassword ? 'text-emerald-400' : 'text-slate-400'} hover:text-emerald-300 dark:hover:text-emerald-500" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  {#if showConfirmPassword}
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 12a3 3 0 11-6 0 3 3 0 016 0z" />
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M2.458 12C3.732 7.943 7.523 5 12 5c4.478 0 8.268 2.943 9.542 7-1.274 4.057-5.064 7-9.542 7-4.477 0-8.268-2.943-9.542-7z" />
                  {:else}
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13.875 18.825A10.05 10.05 0 0112 19c-4.478 0-8.268-2.943-9.543-7a9.97 9.97 0 011.563-3.029m5.858.908a3 3 0 114.243 4.243M9.878 9.878l4.242 4.242M9.878 9.878L3 3m6.878 6.878L21 21" />
                  {/if}
                </svg>
              </button>
            </div>
          </div>

          <div class="flex items-center">
            <input
              id="terms"
              name="agree-terms"
              type="checkbox"
              class="rounded border-gray-300 text-indigo-600 shadow-sm focus:border-indigo-300 focus:ring focus:ring-indigo-200 focus:ring-opacity-50 dark:border-gray-600 dark:bg-gray-800 dark:text-indigo-400 dark:focus:border-indigo-500 dark:focus:ring-indigo-500"
              bind:checked={termsAccepted}
            />
            <label for="terms" class="ml-2 block text-sm text-slate-300 dark:text-gray-600">
              I agree to the <a href="#" class="text-green-400 hover:text-green-300">Terms and Conditions</a>
            </label>
          </div>

          <div>
            <button
              type="submit"
              disabled={!termsAccepted}
              class="group relative w-full flex justify-center py-3 px-4 border border-transparent text-sm font-medium rounded-xl text-white dark:text-gray-900 bg-gradient-to-r from-green-600 to-emerald-600 dark:from-green-700 dark:to-emerald-700 hover:from-green-700 hover:to-emerald-700 dark:hover:from-green-800 dark:hover:to-emerald-800 focus:outline-none focus:ring-2 focus:ring-offset-2 focus:ring-green-500 dark:focus:ring-green-600 transition-all duration-200 shadow-lg hover:shadow-xl transform hover:-translate-y-0.5 disabled:opacity-50 disabled:cursor-not-allowed disabled:transform-none"
            >
              <span class="absolute left-0 inset-y-0 flex items-center pl-3">
                <svg class="h-5 w-5 text-white dark:text-gray-900 group-hover:text-white/90 dark:group-hover:text-gray-900" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7" />
                </svg>
              </span>
              Create Account
            </button>
          </div>
        </form>
      </div>

      <div class="space-y-6">
        <div class="text-center mb-8">
          <h3 class="text-lg font-semibold text-white dark:text-gray-900 mb-4">Or sign up with</h3>
          <div class="relative">
            <div class="absolute inset-0 flex items-center">
              <div class="w-full border-t border-slate-600/50"></div>
            </div>
            <div class="relative flex justify-center">
              <span class="px-4 bg-slate-800 dark:bg-white/90 text-slate-400 dark:text-gray-500">Social Login</span>
            </div>
          </div>
        </div>

        <div class="space-y-3">
          <button
            type="button"
            class="group relative w-full flex justify-center py-3 px-4 border border-slate-600 dark:border-gray-200 text-sm font-medium rounded-xl text-white dark:text-gray-900 bg-slate-700/50 hover:bg-slate-600/50 dark:bg-white/70 dark:hover:bg-white/80 focus:outline-none focus:ring-2 focus:ring-offset-2 focus:ring-green-500 dark:focus:ring-green-600 transition-all duration-200 shadow-md hover:shadow-lg"
          >
            <span class="absolute left-0 inset-y-0 flex items-center pl-3">
              <svg class="h-5 w-5 text-blue-400 dark:text-blue-600 group-hover:text-blue-300 dark:group-hover:text-blue-700" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="currentColor">
                <path d="M22.56 12.25c0-.78-.07-1.53-.2-2.25H12v4.26h5.92c-.26 1.37-1.04 2.53-2.21 3.31v2.77h3.57c2.08-1.92 3.28-4.74 3.28-8.09z" fill="#4285F4"/>
                <path d="M12 23c2.97 0 5.46-.98 7.28-2.66l-3.57-2.77c-.98.66-2.23 1.04-2.29 1.43a4.266 4.266 0 01-2.43 1.2A4.253 4.253 0 017 18.1a4.278 4.278 0 01-1.02-2.64c0-.8.14-1.58.38-2.3A4.252 4.252 0 017 7.98h3V12H8.26v2.35L7 14.21c1.23.86 2.33 1.38 3.45 1.45v2.48z" fill="#34A853"/>
                <path d="M7.38 14.51a4.215 4.215 0 01.69-2.07l.03-.03c.99-1.64 2.27-2.99 4.84-2.99 2.58 0 4.49 1.87 4.85 2.99l.01.02c.36.71.58 1.51.58 2.38s-.22 1.67-.58 2.38c-.37 1.12-2.28 2.99-4.85 2.99-2.57 0-3.85-1.35-4.84-2.99l-.04-.03a4.247 4.247 0 01-.69-2.07c0-.52.1-.97.28-1.38l.06-.1z" fill="#FBBC05"/>
                <path d="M12 23c2.97 0 5.46-.98 7.28-2.66l-3.57-2.77c-.98.66-2.23 1.04-2.29 1.43a4.266 4.266 0 01-2.43 1.2 4.253 4.253 0 01-3.26-4.53A4.278 4.278 0 018 12.2c0-.8.14-1.58.38-2.3A4.252 4.252 0 0112 4.5c2.18 0 4.01.74 5.01 1.81l3.13-3.13C17.15.83 14.56 0 12 0c-6.45 0-11.71 5.26-11.71 11.71S5.55 23 12 23z" fill="#EA4335"/>
              </svg>
            </span>
            Sign up with Google
          </button>

          <button
            type="button"
            class="group relative w-full flex justify-center py-3 px-4 border border-slate-600 dark:border-gray-200 text-sm font-medium rounded-xl text-white dark:text-gray-900 bg-slate-700/50 hover:bg-slate-600/50 dark:bg-white/70 dark:hover:bg-white/80 focus:outline-none focus:ring-2 focus:ring-offset-2 focus:ring-emerald-500 dark:focus:ring-emerald-600 transition-all duration-200 shadow-md hover:shadow-lg"
          >
            <span class="absolute left-0 inset-y-0 flex items-center pl-3">
              <svg class="h-5 w-5 text-indigo-400 dark:text-indigo-600 group-hover:text-indigo-300 dark:group-hover:text-indigo-700" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M16 8a6 6 0 016 6v7h-4v-7a2 2 0 00-2-2 2 2 0 00-2 2v7h-4v-7a6 6 0 016-6zM2 9h4v12H2V9z" />
              </svg>
            </span>
            Sign up with GitHub
          </button>
        </div>
      </div>
    </div>

    <div class="text-center">
      <p class="text-sm text-slate-400 dark:text-gray-500">
        Already have an account?
        <a href="/login" class="font-medium text-green-400 dark:text-green-600 hover:text-green-300 dark:hover:text-green-700 transition-colors ml-1">
          Sign in here
        </a>
      </p>
    </div>
  </div>
</div>