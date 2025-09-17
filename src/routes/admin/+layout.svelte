<script>
  import { page } from '$app/state';
  import { onMount } from 'svelte';
  let collapsed = $state(false);
  let currentPath = $derived(page.url.pathname);
  let showRolesSubmenu = $state(false);
  let mobileMenuOpen = $state(false);
  let profileMenuOpen = $state(false);
  let notificationsMenuOpen = $state(false);
  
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
    <header class="header bg-slate-800/50 backdrop-blur-xl border-b border-slate-600/50 p-4 flex items-center justify-between shadow-lg z-[10000]">
      <h1 class="text-2xl font-bold text-white">Admin Dashboard</h1>
      <div class="flex items-center space-x-4">
        <!-- Notifications Menu -->
        <div class="relative">
          <button class="p-2 text-slate-400 hover:text-white rounded-lg hover:bg-slate-700/50 transition-all duration-200 relative" onclick={() => notificationsMenuOpen = !notificationsMenuOpen}>
            <svg class="h-5 w-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 17h5l-1.405-1.405A2.032 2.032 0 0118 14.158V11a6.002 6.002 0 00-4-5.659V5a2 2 0 10-4 0v.341C7.67 6.165 6 8.388 6 11v3.159c0 .538-.214 1.055-.595 1.436L4 17h5m6 0v1a3 3 0 11-6 0v-1m6 0H9" />
            </svg>
            <!-- Notification Badge -->
            <span class="absolute -top-1 -right-1 bg-red-600 text-white text-xs rounded-full h-5 w-5 flex items-center justify-center font-medium shadow-lg">3</span>
          </button>

          {#if notificationsMenuOpen}
            <div class="fixed top-0 left-0 w-full h-full z-[10001] -m-4" onclick={() => notificationsMenuOpen = false}>
              <div class="absolute right-4 top-16 w-80 bg-slate-800/98 backdrop-blur-2xl rounded-xl border border-slate-600/50 shadow-2xl py-1 pointer-events-none max-h-96 overflow-y-auto notifications-menu">
                <div class="pointer-events-auto">
                  <!-- Header -->
                  <div class="px-4 py-3 border-b border-slate-600/50">
                    <h3 class="text-sm font-semibold text-white">Notifications</h3>
                    <p class="text-xs text-slate-400">3 new notifications</p>
                  </div>
                  
                  <!-- Notification Items -->
                  <div class="space-y-2">
                    <!-- Notification 1 -->
                    <div class="px-4 py-3 hover:bg-slate-700/50 transition-colors duration-200 border-b border-slate-700/50 last:border-b-0">
                      <div class="flex items-start space-x-3">
                        <div class="w-10 h-10 bg-blue-600/20 rounded-lg flex items-center justify-center flex-shrink-0">
                          <svg class="h-5 w-5 text-blue-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12l2 2 4-4m6 2a9 9 0 11-18 0 9 9 0 0118 0z" />
                          </svg>
                        </div>
                        <div class="flex-1 min-w-0">
                          <p class="text-sm font-medium text-white">New user registered</p>
                          <p class="text-xs text-slate-400 mt-1">John Doe just created an account 2 hours ago</p>
                          <p class="text-xs text-slate-500 mt-2">2h ago</p>
                        </div>
                      </div>
                    </div>

                    <!-- Notification 2 -->
                    <div class="px-4 py-3 hover:bg-slate-700/50 transition-colors duration-200 border-b border-slate-700/50 last:border-b-0">
                      <div class="flex items-start space-x-3">
                        <div class="w-10 h-10 bg-emerald-600/20 rounded-lg flex items-center justify-center flex-shrink-0">
                          <svg class="h-5 w-5 text-emerald-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7" />
                          </svg>
                        </div>
                        <div class="flex-1 min-w-0">
                          <p class="text-sm font-medium text-white">Role updated</p>
                          <p class="text-xs text-slate-400 mt-1">Administrator role permissions have been updated</p>
                          <p class="text-xs text-slate-500 mt-2">5h ago</p>
                        </div>
                      </div>
                    </div>

                    <!-- Notification 3 -->
                    <div class="px-4 py-3 hover:bg-slate-700/50 transition-colors duration-200 border-b border-slate-700/50 last:border-b-0">
                      <div class="flex items-start space-x-3">
                        <div class="w-10 h-10 bg-orange-600/20 rounded-lg flex items-center justify-center flex-shrink-0">
                          <svg class="h-5 w-5 text-orange-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 8v4l3 3m6-3a9 9 0 11-18 0 9 9 0 0118 0z" />
                          </svg>
                        </div>
                        <div class="flex-1 min-w-0">
                          <p class="text-sm font-medium text-white">System maintenance</p>
                          <p class="text-xs text-slate-400 mt-1">Scheduled maintenance will occur tomorrow at 2 AM</p>
                          <p class="text-xs text-slate-500 mt-2">1 day ago</p>
                        </div>
                      </div>
                    </div>
                  </div>

                  <!-- Footer -->
                  <div class="px-4 py-3 border-t border-slate-600/50 mt-2">
                    <button class="w-full text-left text-sm text-blue-400 hover:text-blue-300 transition-colors duration-200">
                      View all notifications
                    </button>
                  </div>
                </div>
              </div>
            </div>
          {/if}
        </div>

        <!-- Profile Menu -->
        <div class="relative">
          <button class="flex items-center space-x-3 p-2 rounded-lg hover:bg-slate-700/50 transition-all duration-200" onclick={() => profileMenuOpen = !profileMenuOpen}>
            <div class="w-8 h-8 bg-gradient-to-r from-blue-500 to-indigo-600 rounded-full flex items-center justify-center">
              <span class="text-xs font-medium text-white">JD</span>
            </div>
            <div class="hidden md:block">
              <p class="text-sm font-medium text-white">John Doe</p>
              <p class="text-xs text-slate-400">Administrator</p>
            </div>
            <svg class="h-4 w-4 text-slate-400 ml-1 transition-transform duration-200 {profileMenuOpen ? 'rotate-180' : ''}" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7" />
            </svg>
          </button>

          {#if profileMenuOpen}
            <div class="fixed top-0 left-0 w-full h-full z-[10001] -m-4" onclick={() => profileMenuOpen = false}>
              <div class="absolute right-4 top-16 w-48 bg-slate-800/98 backdrop-blur-2xl rounded-xl border border-slate-600/50 shadow-2xl py-1 pointer-events-none">
                <div class="pointer-events-auto">
                  <a href="/admin/profile" class="flex items-center px-4 py-2 text-sm text-slate-300 hover:bg-slate-700/50 hover:text-white transition-colors duration-200 block">
                    <svg class="h-4 w-4 mr-3" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                      <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M16 7a4 4 0 11-8 0 4 4 0 018 0zM12 14a7 7 0 00-7 7h14a7 7 0 00-7-7z" />
                    </svg>
                    Profile
                  </a>
                  <a href="/admin/settings" class="flex items-center px-4 py-2 text-sm text-slate-300 hover:bg-slate-700/50 hover:text-white transition-colors duration-200 block">
                    <svg class="h-4 w-4 mr-3" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                      <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10.325 4.317c.426-1.756 2.924-1.756 3.35 0a1.724 1.724 0 002.573 1.066c1.543-.94 3.31.826 2.37 2.37a1.724 1.724 0 001.065 2.572c1.756.426 1.756 2.924 0 3.35a1.724 1.724 0 00-1.066 2.573c.94 1.543-.826 3.31-2.37 2.37a1.724 1.724 0 00-2.572 1.065c-.426 1.756-2.924 1.756-3.35 0a1.724 1.724 0 00-2.573-1.066c-1.543.94-3.31-.826-2.37-2.37a1.724 1.724 0 00-1.065-2.572c-1.756-.426-1.756-2.924 0-3.35a1.724 1.724 0 001.066-2.573c-.94-1.543.826-3.31 2.37-2.37.996.608 2.296.07 2.572-1.065z" />
                    </svg>
                    Settings
                  </a>
                  <button class="flex items-center w-full px-4 py-2 text-sm text-slate-300 hover:bg-red-600/50 hover:text-red-300 transition-colors duration-200 text-left block">
                    <svg class="h-4 w-4 mr-3" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                      <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17 16l4-4m0 0l-4-4m4 4H7m6 4v1a3 3 0 01-3 3H6a3 3 0 01-3-3V7a3 3 0 013-3h4a3 3 0 013 3v1" />
                    </svg>
                    Logout
                  </button>
                </div>
              </div>
            </div>
          {/if}
        </div>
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

  :global(.notifications-menu::-webkit-scrollbar) {
    width: 4px;
  }

  :global(.notifications-menu::-webkit-scrollbar-track) {
    background: transparent;
  }

  :global(.notifications-menu::-webkit-scrollbar-thumb) {
    background: rgba(148, 163, 184, 0.5);
    border-radius: 2px;
  }

  :global(.notifications-menu::-webkit-scrollbar-thumb:hover) {
    background: rgba(148, 163, 184, 0.7);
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