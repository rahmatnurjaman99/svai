<script>
  import { onMount } from 'svelte';
  
  let stats = [
    { title: 'Total Users', value: '1,234', change: '+12%', color: 'blue' },
    { title: 'Active Roles', value: '8', change: '+2%', color: 'indigo' },
    { title: 'Permissions', value: '45', change: '0%', color: 'purple' },
    { title: 'Recent Activity', value: '23', change: '+5%', color: 'emerald' }
  ];
</script>

<div class="space-y-6">
  <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-6">
    {#each stats as stat}
      <div class="bg-slate-800/50 backdrop-blur-xl rounded-xl p-6 border border-slate-600/50 hover:border-blue-500/50 transition-all duration-200">
        <div class="flex items-center justify-between">
          <div>
            <p class="text-slate-400 text-sm font-medium">{stat.title}</p>
            <p class="text-2xl font-bold text-white mt-1">{stat.value}</p>
          </div>
          <div class="text-{stat.color}-400">
            <span class="text-sm font-medium {stat.change.startsWith('+') ? 'text-emerald-400' : 'text-red-400'}">{stat.change}</span>
          </div>
        </div>
      </div>
    {/each}
  </div>
  
  <div class="grid grid-cols-1 lg:grid-cols-2 gap-6">
    <div class="bg-slate-800/50 backdrop-blur-xl rounded-xl border border-slate-600/50 p-6">
      <h2 class="text-xl font-semibold text-white mb-4">Recent Users</h2>
      <div class="space-y-3">
        {#each Array(5) as _, i}
          <div class="flex items-center justify-between py-2 border-b border-slate-700/50 last:border-b-0">
            <div class="flex items-center space-x-3">
              <div class="w-8 h-8 bg-blue-600/20 rounded-full flex items-center justify-center">
                <span class="text-xs font-medium text-blue-400">U{i + 1}</span>
              </div>
              <div>
                <p class="text-white font-medium">User {i + 1}</p>
                <p class="text-slate-400 text-sm">user{i + 1}@example.com</p>
              </div>
            </div>
            <span class="text-slate-400 text-sm">Admin</span>
          </div>
        {/each}
      </div>
    </div>
    
    <div class="bg-slate-800/50 backdrop-blur-xl rounded-xl border border-slate-600/50 p-6">
      <h2 class="text-xl font-semibold text-white mb-4">System Activity</h2>
      <div class="space-y-3">
        {#each Array(5) as _, i}
          <div class="flex items-center justify-between py-2 border-b border-slate-700/50 last:border-b-0">
            <div>
              <p class="text-white font-medium">Login attempt</p>
              <p class="text-slate-400 text-sm">2 minutes ago</p>
            </div>
            <span class="px-2 py-1 bg-emerald-600/20 text-emerald-400 text-xs rounded">Success</span>
          </div>
        {/each}
      </div>
    </div>
  </div>
  
  <div class="bg-slate-800/50 backdrop-blur-xl rounded-xl border border-slate-600/50 p-6">
    <h2 class="text-xl font-semibold text-white mb-4">Quick Actions</h2>
    <div class="grid grid-cols-1 md:grid-cols-3 gap-4">
      <button class="bg-blue-600/20 hover:bg-blue-600/30 border border-blue-500/30 text-blue-300 px-4 py-3 rounded-lg transition-all duration-200 text-center">
        <svg class="h-5 w-5 mx-auto mb-2" fill="none" stroke="currentColor" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 4.354a4 4 0 110 5.292M15 21H3v-1a6 6 0 0112 0v1zm0 0h6v-1a6 6 0 00-9-5.197m13.5-8a2.5 2.5 0 11-5 0 2.5 2.5 0 015 0z" />
        </svg>
        Add User
      </button>
      
      <button class="bg-indigo-600/20 hover:bg-indigo-600/30 border border-indigo-500/30 text-indigo-300 px-4 py-3 rounded-lg transition-all duration-200 text-center">
        <svg class="h-5 w-5 mx-auto mb-2" fill="none" stroke="currentColor" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10.325 4.317c.426-1.756 2.924-1.756 3.35 0a1.724 1.724 0 002.573 1.066c1.543-.94 3.31.826 2.37 2.37a1.724 1.724 0 001.065 2.572c1.756.426 1.756 2.924 0 3.35a1.724 1.724 0 00-1.066 2.573c.94 1.543-.826 3.31-2.37 2.37a1.724 1.724 0 00-2.572 1.065c-.426 1.756-2.924 1.756-3.35 0a1.724 1.724 0 00-2.573-1.066c-1.543.94-3.31-.826-2.37-2.37a1.724 1.724 0 00-1.065-2.572c-1.756-.426-1.756-2.924 0-3.35a1.724 1.724 0 001.066-2.573c-.94-1.543.826-3.31 2.37-2.37.996.608 2.296.07 2.572-1.065z" />
        </svg>
        Manage Roles
      </button>
      
      <button class="bg-purple-600/20 hover:bg-purple-600/30 border border-purple-500/30 text-purple-300 px-4 py-3 rounded-lg transition-all duration-200 text-center">
        <svg class="h-5 w-5 mx-auto mb-2" fill="none" stroke="currentColor" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12h6m-6 4h6m2 5H7a2 2 0 01-2-2V5a2 2 0 012-2h5.586a1 1 0 01.707.293l5.414 5.414a1 1 0 01.293.707V19a2 2 0 01-2 2z" />
        </svg>
        Generate Report
      </button>
    </div>
  </div>
</div>

<style>
  .backdrop-blur-xl {
    backdrop-filter: blur(20px);
  }
</style>