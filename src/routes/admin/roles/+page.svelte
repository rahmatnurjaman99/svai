<script lang="ts">
  import { onMount } from 'svelte';
  
  interface Role {
    id: number;
    name: string;
    description: string;
    permissions: number;
    users: number;
    color: string;
  }
  
  interface Permission {
    name: string;
    modules: string[];
    role: string;
  }
  
  let roles: Role[] = [
    { id: 1, name: 'Super Admin', description: 'Full system access', permissions: 100, users: 3, color: 'bg-red-600/20' },
    { id: 2, name: 'Admin', description: 'Manage users and content', permissions: 85, users: 5, color: 'bg-blue-600/20' },
    { id: 3, name: 'Editor', description: 'Content management', permissions: 60, users: 12, color: 'bg-indigo-600/20' },
    { id: 4, name: 'Moderator', description: 'Community management', permissions: 40, users: 8, color: 'bg-purple-600/20' },
    { id: 5, name: 'User', description: 'Basic access', permissions: 20, users: 150, color: 'bg-emerald-600/20' }
  ];
  
  let activeRole: Role | Permission | null = $state(null);
  let showPermissions = $state(false);
  let permissions: Permission[] = [
    { name: 'User Management', modules: ['Create', 'Edit', 'Delete', 'View'], role: 'Admin' },
    { name: 'Content Management', modules: ['Publish', 'Edit', 'Delete', 'Review'], role: 'Editor' },
    { name: 'System Settings', modules: ['Configuration', 'Backup', 'Logs'], role: 'Super Admin' },
    { name: 'Reports', modules: ['View', 'Export', 'Generate'], role: 'Admin' },
    { name: 'User Permissions', modules: ['Assign', 'Revoke', 'Audit'], role: 'Super Admin' }
  ];
</script>

<div class="space-y-6">
  <div class="flex items-center justify-between">
    <div>
      <h1 class="text-2xl font-bold text-white">Roles & Permissions</h1>
      <p class="text-slate-400 mt-1">Manage user roles and system permissions</p>
    </div>
    <div class="flex items-center space-x-3">
      <button class="bg-blue-600 hover:bg-blue-700 text-white px-4 py-2 rounded-lg font-medium transition-colors duration-200 flex items-center space-x-2">
        <svg class="h-4 w-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 4v16m8-8H4" />
        </svg>
        <span>Create Role</span>
      </button>
      <button class="bg-indigo-600 hover:bg-indigo-700 text-white px-4 py-2 rounded-lg font-medium transition-colors duration-200 flex items-center space-x-2" onclick={() => showPermissions = !showPermissions}>
        <svg class="h-4 w-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12h6m-6 4h6m2 5H7a2 2 0 01-2-2V5a2 2 0 012-2h5.586a1 1 0 01.707.293l5.414 5.414a1 1 0 01.293.707V19a2 2 0 01-2 2z" />
        </svg>
        <span>Permissions</span>
      </button>
    </div>
  </div>
  
  <div class="grid grid-cols-1 lg:grid-cols-2 gap-6">
    <!-- Roles Section -->
    <div class="bg-slate-800/50 backdrop-blur-xl rounded-xl border border-slate-600/50 p-6">
      <h2 class="text-xl font-semibold text-white mb-4">Role Management</h2>
      <div class="space-y-3">
        {#each roles as role}
          <div class="flex items-center justify-between p-3 bg-slate-700/30 rounded-lg hover:bg-slate-700/50 transition-all duration-200 cursor-pointer ring-0 hover:ring-1 hover:ring-blue-400/30 {activeRole === role ? 'ring-2 ring-blue-500/30' : ''}" 
               onclick={() => activeRole = (activeRole === role ? null : role)}>
            <div class="flex items-center space-x-3">
              <div class="w-10 h-10 {role.color} rounded-lg flex items-center justify-center">
                <span class="text-white font-medium text-sm">{role.name.split(' ').map(n => n[0]).join('')}</span>
              </div>
              <div>
                <p class="text-white font-medium">{role.name}</p>
                <p class="text-slate-400 text-sm">{role.description}</p>
              </div>
            </div>
            <div class="text-right">
              <div class="text-sm font-medium text-white">{role.permissions}%</div>
              <div class="text-xs text-slate-400">{role.users} users</div>
            </div>
          </div>
        {/each}
      </div>
      
      {#if activeRole && 'permissions' in activeRole}
        <div class="mt-4 p-4 bg-blue-600/10 border border-blue-500/20 rounded-lg">
          <h3 class="text-white font-medium mb-2">Selected: {activeRole.name}</h3>
          <div class="flex items-center justify-between">
            <span class="text-slate-300">Permission Level: {activeRole.permissions}%</span>
            <button class="bg-blue-600 hover:bg-blue-700 text-white px-3 py-1 rounded text-sm transition-colors">
              Edit Role
            </button>
          </div>
        </div>
      {/if}
    </div>
    
    <!-- Permissions Overview -->
    <div class="bg-slate-800/50 backdrop-blur-xl rounded-xl border border-slate-600/50 p-6">
      <h2 class="text-xl font-semibold text-white mb-4">Permission Statistics</h2>
      <div class="space-y-4">
        <div class="flex items-center justify-between py-2 border-b border-slate-700/50">
          <span class="text-slate-300">Total Roles</span>
          <span class="text-white font-medium">{roles.length}</span>
        </div>
        <div class="flex items-center justify-between py-2 border-b border-slate-700/50">
          <span class="text-slate-300">Total Permissions</span>
          <span class="text-white font-medium">125</span>
        </div>
        <div class="flex items-center justify-between py-2 border-b border-slate-700/50">
          <span class="text-slate-300">Active Users</span>
          <span class="text-white font-medium">178</span>
        </div>
        <div class="flex items-center justify-between py-2">
          <span class="text-slate-300">Audit Logs</span>
          <div class="flex items-center space-x-2">
            <span class="text-white font-medium">24h: 45</span>
            <button class="text-blue-400 hover:text-blue-300 text-sm">View Logs</button>
          </div>
        </div>
      </div>
    </div>
  </div>
  
  <!-- Detailed Permissions (Collapsible) -->
  {#if showPermissions}
    <div class="bg-slate-800/50 backdrop-blur-xl rounded-xl border border-slate-600/50 p-6">
      <h2 class="text-xl font-semibold text-white mb-6">Detailed Permissions</h2>
      <div class="space-y-4">
        {#each permissions as permission}
          <div class="border border-slate-700/50 rounded-lg overflow-hidden">
            <div class="px-4 py-3 bg-slate-700/30 cursor-pointer flex items-center justify-between" onclick={() => activeRole = activeRole === permission ? null : permission}>
              <div class="flex items-center space-x-3">
                <div class="w-2 h-2 bg-blue-400 rounded-full"></div>
                <h3 class="text-white font-medium">{permission.name}</h3>
              </div>
              <div class="flex items-center space-x-2">
                <span class="text-xs text-slate-400">{permission.modules.length} modules</span>
                <svg class="h-4 w-4 text-slate-400 {activeRole === permission ? 'rotate-180' : ''} transition-transform duration-200" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7" />
                </svg>
              </div>
            </div>
            
            {#if activeRole === permission}
              <div class="px-4 py-3 bg-slate-800/50">
                <div class="grid grid-cols-2 md:grid-cols-4 gap-2 mb-3">
                  {#each permission.modules as module}
                    <div class="bg-slate-700/30 border border-slate-600/50 rounded px-3 py-2 text-center">
                      <p class="text-xs text-white font-medium">{module}</p>
                      <div class="flex items-center justify-center space-x-1 mt-1">
                        <div class="w-2 h-2 bg-emerald-400 rounded-full"></div>
                        <span class="text-xs text-emerald-400">Enabled</span>
                      </div>
                    </div>
                  {/each}
                </div>
                <div class="flex items-center justify-between text-sm">
                  <span class="text-slate-400">Required Role: <span class="text-white font-medium">{permission.role}</span></span>
                  <div class="flex space-x-2">
                    <button class="text-blue-400 hover:text-blue-300 px-2 py-1 rounded text-xs transition-colors">Edit</button>
                    <button class="text-indigo-400 hover:text-indigo-300 px-2 py-1 rounded text-xs transition-colors">Audit</button>
                  </div>
                </div>
              </div>
            {/if}
          </div>
        {/each}
      </div>
    </div>
  {/if}
  
  <!-- Action Buttons -->
  <div class="flex items-center justify-center space-x-4 pt-6 border-t border-slate-700/50">
    <button class="bg-emerald-600 hover:bg-emerald-700 text-white px-6 py-3 rounded-lg font-medium transition-colors duration-200 flex items-center space-x-2">
      <svg class="h-4 w-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7" />
      </svg>
      <span>Save Changes</span>
    </button>
    <button class="bg-slate-700 hover:bg-slate-600 text-white px-6 py-3 rounded-lg font-medium transition-colors duration-200">
      Export Permissions
    </button>
    <button class="bg-slate-700 hover:bg-slate-600 text-white px-6 py-3 rounded-lg font-medium transition-colors duration-200">
      Import Template
    </button>
  </div>
</div>

<style lang="css">
  @reference "tailwindcss";
  
  .backdrop-blur-xl {
    backdrop-filter: blur(20px);
  }
  
  .rotate-180 {
    transform: rotate(180deg);
  }
</style>