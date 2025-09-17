<script>
  import { onMount } from 'svelte';
  
  let users = [
    { id: 1, name: 'John Doe', email: 'john@example.com', role: 'Admin', status: 'Active', lastLogin: '2024-01-15', actions: 'Edit | Delete' },
    { id: 2, name: 'Jane Smith', email: 'jane@example.com', role: 'Editor', status: 'Active', lastLogin: '2024-01-14', actions: 'Edit | Delete' },
    { id: 3, name: 'Bob Johnson', email: 'bob@example.com', role: 'User', status: 'Inactive', lastLogin: '2024-01-10', actions: 'Edit | Delete' },
    { id: 4, name: 'Alice Brown', email: 'alice@example.com', role: 'Admin', status: 'Active', lastLogin: '2024-01-13', actions: 'Edit | Delete' },
    { id: 5, name: 'Charlie Wilson', email: 'charlie@example.com', role: 'Editor', status: 'Active', lastLogin: '2024-01-12', actions: 'Edit | Delete' }
  ];
  
  let searchTerm = '';
  let filteredUsers = [];
  
  $: filteredUsers = users.filter(user => 
    user.name.toLowerCase().includes(searchTerm.toLowerCase()) || 
    user.email.toLowerCase().includes(searchTerm.toLowerCase())
  );
</script>

<div class="space-y-6">
  <div class="flex items-center justify-between">
    <div>
      <h1 class="text-2xl font-bold text-white">User Management</h1>
      <p class="text-slate-400 mt-1">Manage all user accounts and permissions</p>
    </div>
    <button class="bg-blue-600 hover:bg-blue-700 text-white px-6 py-2 rounded-lg font-medium transition-colors duration-200 flex items-center space-x-2">
      <svg class="h-4 w-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 4v16m8-8H4" />
      </svg>
      <span>Add New User</span>
    </button>
  </div>
  
  <div class="bg-slate-800/50 backdrop-blur-xl rounded-xl border border-slate-600/50 p-6">
    <div class="flex items-center justify-between mb-6">
      <div class="flex items-center space-x-4">
        <div class="relative">
          <svg class="absolute left-3 top-1/2 transform -translate-y-1/2 h-4 w-4 text-slate-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M21 21l-6-6m2-5a7 7 0 11-14 0 7 7 0 0114 0z" />
          </svg>
          <input
            bind:value={searchTerm}
            type="text"
            placeholder="Search users..."
            class="pl-10 pr-4 py-2 bg-slate-700/50 border border-slate-600/50 rounded-lg text-white placeholder-slate-400 focus:outline-none focus:ring-2 focus:ring-blue-500/50 w-64"
          />
        </div>
        <div class="text-sm text-slate-400">Showing {filteredUsers.length} of {users.length} users</div>
      </div>
      
      <div class="flex items-center space-x-2">
        <button class="p-2 text-slate-400 hover:text-white rounded-lg hover:bg-slate-700/50 transition-colors">
          <svg class="h-4 w-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 16v1a3 3 0 003 3h10a3 3 0 003-3v-1m-4-4l-4 4m0 0l-4-4m4 4V4" />
          </svg>
        </button>
        <button class="p-2 text-slate-400 hover:text-white rounded-lg hover:bg-slate-700/50 transition-colors">
          <svg class="h-4 w-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 16v1a3 3 0 003 3h10a3 3 0 003-3v-1m-4-4l-4 4m0 0l-4-4m4 4V4" />
          </svg>
        </button>
      </div>
    </div>
    
    <div class="overflow-x-auto">
      <table class="w-full text-sm">
        <thead>
          <tr class="border-b border-slate-700/50">
            <th class="text-left py-3 px-4 text-slate-300 font-medium">Name</th>
            <th class="text-left py-3 px-4 text-slate-300 font-medium">Email</th>
            <th class="text-left py-3 px-4 text-slate-300 font-medium">Role</th>
            <th class="text-left py-3 px-4 text-slate-300 font-medium">Status</th>
            <th class="text-left py-3 px-4 text-slate-300 font-medium">Last Login</th>
            <th class="text-left py-3 px-4 text-slate-300 font-medium">Actions</th>
          </tr>
        </thead>
        <tbody class="divide-y divide-slate-700/50">
          {#each filteredUsers as user}
            <tr class="hover:bg-slate-700/30 transition-colors duration-150">
              <td class="py-3 px-4">
                <div class="flex items-center space-x-3">
                  <div class="w-8 h-8 bg-gradient-to-r from-blue-500 to-indigo-600 rounded-full flex items-center justify-center">
                    <span class="text-xs font-medium text-white">{user.name.split(' ').map(n => n[0]).join('')}</span>
                  </div>
                  <div>
                    <p class="text-white font-medium">{user.name}</p>
                    <p class="text-slate-400 text-xs">ID: {user.id}</p>
                  </div>
                </div>
              </td>
              <td class="py-3 px-4 text-slate-300">{user.email}</td>
              <td class="py-3 px-4">
                <span class="inline-flex px-2 py-1 text-xs font-medium rounded-full bg-blue-600/20 text-blue-300 border border-blue-500/30">
                  {user.role}
                </span>
              </td>
              <td class="py-3 px-4">
                <span class="inline-flex px-2 py-1 text-xs font-medium rounded-full {user.status === 'Active' ? 'bg-emerald-600/20 text-emerald-300 border-emerald-500/30' : 'bg-red-600/20 text-red-300 border-red-500/30'}">
                  {user.status}
                </span>
              </td>
              <td class="py-3 px-4 text-slate-300">{user.lastLogin}</td>
              <td class="py-3 px-4">
                <div class="flex items-center space-x-2 text-sm">
                  <button class="text-blue-400 hover:text-blue-300 p-1 rounded transition-colors">Edit</button>
                  <button class="text-red-400 hover:text-red-300 p-1 rounded transition-colors">Delete</button>
                </div>
              </td>
            </tr>
          {/each}
        </tbody>
      </table>
    </div>
    
    {#if filteredUsers.length === 0}
      <div class="text-center py-12">
        <svg class="h-12 w-12 text-slate-500 mx-auto mb-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17 20h5v-2a3 3 0 00-5.356-1.857M17 20H7m10 0v-2c0-.656-.126-1.283-.356-1.857M7 20H2v-2a3 3 0 015.356-1.857M7 20v-2c0-.656.126-1.283.356-1.857m0 0a5.002 5.002 0 019.288 0M15 7a3 3 0 11-6 0 3 3 0 016 0zm6 3a2 2 0 11-4 0 2 2 0 014 0zM7 10a2 2 0 11-4 0 2 2 0 014 0z" />
        </svg>
        <h3 class="text-white font-medium mb-2">No users found</h3>
        <p class="text-slate-400">Try adjusting your search criteria</p>
      </div>
    {/if}
  </div>
  
  <div class="flex items-center justify-between text-sm text-slate-400">
    <div>Showing page 1 of 1</div>
    <div class="flex space-x-2">
      <button class="px-3 py-1 bg-slate-700/50 rounded disabled:opacity-50" disabled>Previous</button>
      <button class="px-3 py-1 bg-blue-600 text-white rounded">1</button>
      <button class="px-3 py-1 bg-slate-700/50 rounded disabled:opacity-50" disabled>Next</button>
    </div>
  </div>
</div>

<style>
  .backdrop-blur-xl {
    backdrop-filter: blur(20px);
  }
</style>