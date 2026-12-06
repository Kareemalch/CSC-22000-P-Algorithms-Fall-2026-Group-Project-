def rob(self, root: TreeNode | None) -> int:
    def dfs(r):
        if not (r): 
            return [0,0]
        left_rob, left_skip =  dfs(r.left)
        right_rob, right_skip = dfs(r.right)
        
        rob_curr = r.val + left_skip + right_skip
        skip_curr =  max(left_rob, left_skip) + max(right_rob, right_skip)

        return [rob_curr, skip_curr]
    return max(dfs(root))
