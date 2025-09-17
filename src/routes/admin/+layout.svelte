<script>
  import { page } from '$app/state';
  import { onMount } from 'svelte';
  let collapsed = $state(false);
  let currentPath = $derived(page.url.pathname);
  let showRolesSubmenu = $state(false);
  let mobileMenuOpen = $state(false);
  
  const menuItems = [
    { name: 'Dashboard', path: '/admin', icon: 'M3 12l2-2m0 0l7-7 7 7M5 10v10a1 1 0 001 1h3m10-11l2 2m-2-2v10a1 1 0 01-1 1h-3m-6 0a1 1 0 001-1v-4a1 1 0 011-1h2a1 1 0 011 1v4a1 1 0 001 1m-6 0h6' },
    { name: 'Users', path: '/admin/users', icon: 'M12 4.354a4 4 0 110 5.292M15 21H3v-1a6 6 0 0112 0v1zm0 0h6v-1a6 6 0 00-9-5.197m13.5-8a2.5 2.5 0 11-5 0 2.5 2.5 0 015 0z' },
    { name: 'Roles & Permissions', path: null, icon: 'M10.325 4.317c.426-1.756 2.924-1.756 3.35 0a1.724 1.724 0 002.573 1.066c1.543-.94 3.31.826 2.37 2.37a1.724 1.724 0 001.065 2.572c1.756.426 1.756 2.924 0 3.35a1.724 1.724 0 00-1.066 2.573c.94 1.543-.826 3.31-2.37 2.37a1.724 1.724 0 00-2.572 1.065c-.426 1.756-2.924 1.756-3.35 0a1.724 1.724 0 00-2.573-1.066c-1.543.94-3.31-.826-2.37-2.37a1.724 1.724 0 00-1.065-2.572c-1.756-.426-1.756-2.924 0-3.35a1.724 1.724 0 001.066-2.573c-.94-1.543.826-3.31 2.37-2.37.996.608 2.296.07 2.572-1.065z', subItems: [
      { name: 'Roles', path: '/admin/roles' },
      { name: 'Permissions', path: '/admin/permissions' }
    ] }
  ];
  
  function toggleMobileMenu() {
    mobileMenuOpen = !mobileMenuOpen;
  }
</script>

<svelte:head>
  <title>Admin Dashboard</title>
</svelte:head>

<div class="min-h-screen bg-gradient-to-br from-slate-900 via-blue-900 to-indigo-900 text-white flex">
  <!-- Mobile Menu Button -->
  <button class="md:hidden fixed top-4 left-4 z-50 p-2 bg-slate-800/50 backdrop-blur-xl rounded-lg border border-slate-600/50" onclick={toggleMobileMenu}>
    <svg class="h-6 w-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
      <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h16" />
    </svg>
  </button>

  <!-- Sidebar -->
  <div class="sidebar {collapsed ? 'w-20' : 'w-64'} {mobileMenuOpen ? 'open' : ''} bg-slate-800/50 backdrop-blur-xl border-r border-slate-600/50 transition-all duration-300 overflow-hidden shadow-2xl md:relative fixed md:w-auto w-full h-full md:h-auto">
    <!-- Mobile Close Button -->
    <button class="md:hidden absolute top-4 right-4 z-50 p-2 bg-slate-800/50 backdrop-blur-xl rounded-lg border border-slate-600/50" onclick={() => mobileMenuOpen = false}>
      <svg class="h-6 w-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12" />
      </svg>
    </button>
  
    <div class="p-4">
      <button onclick={() => collapsed = !collapsed} class="w-full flex items-center justify-center md:justify-start space-x-2 md:space-x-4 text-blue-400 hover:text-blue-300 transition-all duration-200 rounded-xl">
        <svg class="h-6 w-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h16" />
        </svg>
        {#if !collapsed}
          <span class="text-lg font-semibold">Admin Panel</span>
        {/if}
      </button>
    </div>
    
    <nav class="mt-6">
      {#each menuItems as item}
        {#if item.subItems}
          <!-- Collapsible Menu -->
          <div class="mb-2">
            <button
              class="menu-item w-full flex items-center px-4 py-3 text-slate-300 hover:bg-slate-700/50 hover:text-white transition-all duration-200 rounded-xl {showRolesSubmenu ? 'bg-gradient-to-r from-blue-600/30 to-indigo-600/30 text-blue-300' : ''}"
              onclick={() => showRolesSubmenu = !showRolesSubmenu}
            >
              <svg class="h-5 w-5 mr-3 flex-shrink-0" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d={item.icon} />
              </svg>
              {#if !collapsed}
                <span class="flex-1 text-left">{item.name}</span>
              {/if}
              <svg class="h-4 w-4 ml-auto transition-transform duration-200 {showRolesSubmenu ? 'rotate-180' : ''} {collapsed ? 'hidden' : ''}" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7" />
              </svg>
            </button>
            
            <!-- Submenu -->
            <div class="submenu ml-0 md:ml-8 space-y-1 {collapsed || !showRolesSubmenu ? 'hidden' : ''} transition-all duration-200 overflow-hidden">
              {#each item.subItems as subItem}
                <a href={subItem.path} class="block px-6 py-2 text-sm text-slate-400 hover:text-white hover:bg-slate-700/50 rounded-r-lg transition-all duration-200 {currentPath === subItem.path ? 'bg-blue-600/30 text-blue-300' : ''}" onclick={() => mobileMenuOpen = false}>
                  {subItem.name}
                </a>
              {/each}
            </div>
          </div>
        {:else}
          <!-- Regular Menu Item -->
          <a
            href={item.path}
            class="menu-item flex items-center px-4 py-3 text-slate-300 hover:bg-slate-700/50 hover:text-white transition-all duration-200 rounded-xl {currentPath === item.path ? 'bg-gradient-to-r from-blue-600/30 to-indigo-600/30 text-blue-300' : ''}"
            onclick={() => mobileMenuOpen = false}
          >
            <svg class="h-5 w-5 mr-3 flex-shrink-0" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d={item.icon} />
            </svg>
            {#if !collapsed}
              <span class="flex-1">{item.name}</span>
            {/if}
          </a>
        {/if}
      {/each}
    </nav>
  </div>
  
  <!-- Main Content -->
  <div class="content flex-1 flex flex-col overflow-hidden">
    <header class="header bg-slate-800/50 backdrop-blur-xl border-b border-slate-600/50 p-4 flex items-center justify-between shadow-lg">
      <h1 class="text-2xl font-bold text-white">Admin Dashboard</h1>
      <div class="flex items-center space-x-4">
        <button class="p-2 text-slate-400 hover:text-white rounded-lg hover:bg-slate-700/50 transition-all duration-200">
          <svg class="h-5 w-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 17h5l-1.405-1.405A2.032 2.032 0 0118 14.158V11a6.002 6.002 0 00-4-5.659V5a2 2 0 10-4 0v.341C7.67 6.165 6 8.388 6 11v3.159c0 .538-.214 1.055-.595 1.436L4 17h5m6 0v1a3 3 0 11-6 0v-1m6 0H9" />
          </svg>
        </button>
      </div>
    </header>
    
    <main class="flex-1 overflow-y-auto p-6 bg-slate-900/20 md:p-6 p-2">
      <slot />
    </main>
  </div>
</div>

<style>
  .backdrop-blur-xl {
    backdrop-filter: blur(20px);
  }

  @media (max-width: 768px) {
    .sidebar {
      width: 100% !important;
      position: fixed;
      z-index: 50;
      height: 100vh;
      transform: translateX(-100%);
      transition: transform 0.3s ease-in-out;
    }

    .sidebar.open {
      transform: translateX(0);
    }

    .content {
      margin-left: 0 !important;
      padding-top: 60px;
    }

    .header {
      padding: 1rem;
    }

    .menu-item {
      flex-direction: column !important;
      text-align: center;
      padding: 0.75rem;
    }

    .submenu {
      margin-left: 0 !important;
      padding-left: 1rem;
    }
  }
</style>